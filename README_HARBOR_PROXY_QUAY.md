# Harbor Proxy + Red Hat Quay Runbook

This guide documents:

- Harbor installation on OpenShift in **proxy-focused mode**
- Harbor proxy-cache configuration for **Docker Hub**
- Red Hat Quay installation and one org/project (`library`) preparation
- Library copy script flow (Harbor -> Quay) with script source

> Notes
>
> - "Qualy" in this document refers to **Red Hat Quay**.
> - This runbook is based on practical troubleshooting from this environment (SCC, network egress, proxy cache path format, etc.).

---

## 1) Harbor on OpenShift (Proxy Mode Focus)

### 1.1 Prerequisites

- OpenShift cluster access (`oc`)
- Helm installed
- Git installed
- Route/domain available in cluster (`apps.<cluster-domain>`)
- Access to required upstream registries (or an internal upstream Harbor proxy)

### 1.2 Create project

```bash
oc new-project harbor-proxy
```

### 1.3 Get Harbor Helm chart (when `helm.goharbor.io` is unreachable)

```bash
git clone https://github.com/goharbor/harbor-helm.git
cd harbor-helm
git checkout v1.18.3
```

### 1.4 Minimal values for proxy-focused deployment

Create `values-proxy.yaml` (final version can be adjusted in repo later):

```yaml
expose:
  type: ingress
  tls:
    enabled: false
  ingress:
    hosts:
      core: harbor-proxy.apps.<cluster-domain>
    annotations:
      route.openshift.io/termination: "edge"

externalURL: https://harbor-proxy.apps.<cluster-domain>
harborAdminPassword: "<CHANGE_ME>"

# proxy-focused: disable optional components
notary:
  enabled: false
trivy:
  enabled: false
chartmuseum:
  enabled: false

# OpenShift SCC compatibility (avoid seccomp policy issues)
containerSecurityContext:
  seccompProfile: null
podSecurityContext:
  seccompProfile: null

persistence:
  enabled: true
```

### 1.5 SCC compatibility on OpenShift

If pods are blocked by restricted SCC (`runAsUser` / `fsGroup` rules), grant `anyuid` to default SA in namespace:

```bash
oc adm policy add-scc-to-user anyuid -z default -n harbor-proxy
```

### 1.6 Install Harbor

```bash
helm upgrade --install harbor-proxy . -n harbor-proxy -f values-proxy.yaml
```

### 1.7 Verify

```bash
oc get pods -n harbor-proxy
oc get route -n harbor-proxy
oc get ingress -n harbor-proxy
```

---

## 2) Configure Harbor Proxy Cache for Docker Hub

### 2.1 Add Docker Hub endpoint in Harbor

Harbor UI:

1. **Administration -> Registries -> New Endpoint**
2. Provider: Docker Registry
3. URL: `https://registry-1.docker.io`
4. (Optional but recommended) add Docker Hub credentials
5. Test connection and save

### 2.2 Create proxy-cache project

Harbor UI:

1. **Projects -> New Project**
2. Name example: `docker.io`
3. Enable **Proxy Cache**
4. Select endpoint created in 2.1

### 2.3 Pull format through Harbor proxy cache

```bash
podman pull harbor-proxy.apps.<cluster-domain>/docker.io/library/nginx:latest
```

Important path rule:

```text
<harbor-host>/<proxy-project>/<upstream-repository>:<tag>
```

### 2.4 Common Docker Hub proxy failures

- `500 Internal Server Error` with logs showing `production.cloudfront.docker.com`:
  - network egress policy/firewall blocks Docker Hub CDN path
- `toomanyrequests` / `429`:
  - use authenticated endpoint credentials to avoid anonymous rate limits

Required Docker Hub egress endpoints (cluster/network side):

- `registry-1.docker.io:443`
- `auth.docker.io:443`
- `production.cloudfront.docker.com:443`

---

## 3) Red Hat Quay Installation + `library` Project Preparation

## 3.1 Install Quay Operator (OpenShift)

High-level:

1. Open OperatorHub
2. Install **Red Hat Quay Operator** in target namespace/operator scope
3. Create required Quay custom resources per your platform standard

> Keep operator/channel selection aligned with your OpenShift compatibility matrix.

### 3.2 Create organization/repository scope

In Quay UI:

1. Create/select organization (example: `test`)
2. Create repository `library` (or plan per-image repositories under org)

### 3.3 Robot account

For automation, use a robot account:

1. Organization -> Robot Accounts
2. Create robot and assign permissions
3. Use robot credentials for push/pull auth

> In many Quay setups, robot cannot reliably create brand-new repositories by first push.
> Recommended: pre-create repositories (UI/API) or create with admin API token in script.

---

## 4) Harbor `library` -> Quay copy script (how it works)

This script:

1. Lists repositories in Harbor project (`library`)
2. Lists all tags per repository
3. Optionally creates missing Quay repository (`QUAY_API_TOKEN` required)
4. Copies images via `podman pull`, `podman tag`, `podman push`
5. Supports dry-run mode

### Required tools

- `podman`
- `curl`
- `jq`
- `python3`

### Environment variables (main)

- `HARBOR_HOST`, `HARBOR_PROJECT`, `HARBOR_USERNAME`, `HARBOR_PASSWORD`
- `QUAY_HOST`, `QUAY_ORG`, `QUAY_API_TOKEN`
- `DRY_RUN=true|false`
- `PAGE_SIZE=100` (Harbor API practical limit)

### Script source (`lib_copy.sh`)

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

# ---------- Config ----------
: "${HARBOR_HOST:=harbor-proxy.apps.ocp-01.my.com}"
: "${HARBOR_PROJECT:=library}"
: "${HARBOR_USERNAME:=}"
: "${HARBOR_PASSWORD:=}"

: "${QUAY_HOST:=quay-registry.my.com}"
: "${QUAY_ORG:=test}"
: "${QUAY_API_TOKEN:=}"          # required to auto-create repo
: "${QUAY_VISIBILITY:=private}"  # private|public

: "${PAGE_SIZE:=100}"            # Harbor API: keep <= 100
: "${DRY_RUN:=true}"             # true=print only
: "${FLATTEN_REPO_NAMES:=true}"  # nested repo path -> '-' for Quay repo name

log(){ printf '[%s] %s\n' "$(date -u +'%Y-%m-%dT%H:%M:%SZ')" "$*"; }
die(){ echo "ERROR: $*" >&2; exit 1; }
need(){ command -v "$1" >/dev/null 2>&1 || die "Missing command: $1"; }

need podman; need curl; need jq; need python3

[[ -n "$HARBOR_USERNAME" && -n "$HARBOR_PASSWORD" ]] || die "Set HARBOR_USERNAME and HARBOR_PASSWORD"
(( PAGE_SIZE > 100 )) && PAGE_SIZE=100

# trust existing podman sessions; prompt if missing
podman login --get-login "$HARBOR_HOST" >/dev/null 2>&1 || podman login "$HARBOR_HOST"
podman login --get-login "$QUAY_HOST"   >/dev/null 2>&1 || podman login "$QUAY_HOST"

urlencode() {
  python3 -c 'import sys,urllib.parse;print(urllib.parse.quote(sys.argv[1], safe=""))' "$1"
}

repo_name_for_quay() {
  local src="$1" # e.g. library/nginx or library/team/app
  local short="${src#${HARBOR_PROJECT}/}"
  if [[ "$FLATTEN_REPO_NAMES" == "true" ]]; then
    short="${short//\//-}"  # team/app -> team-app
  fi
  echo "$short"
}

# ---------- Harbor API ----------
get_repositories() {
  local page=1
  while true; do
    local body count
    body="$(curl -fsSL -u "$HARBOR_USERNAME:$HARBOR_PASSWORD" \
      "https://$HARBOR_HOST/api/v2.0/projects/$HARBOR_PROJECT/repositories?page=$page&page_size=$PAGE_SIZE")"
    count="$(jq 'length' <<<"$body")"
    (( count == 0 )) && break
    jq -r '.[].name' <<<"$body"
    ((page++))
  done
}

get_tags_for_repo() {
  local repo="$1"
  local repo_in_project="${repo#${HARBOR_PROJECT}/}" # Harbor API path format
  local enc page=1
  enc="$(urlencode "$repo_in_project")"

  while true; do
    local body count
    body="$(curl -fsSL -u "$HARBOR_USERNAME:$HARBOR_PASSWORD" \
      "https://$HARBOR_HOST/api/v2.0/projects/$HARBOR_PROJECT/repositories/$enc/artifacts?page=$page&page_size=$PAGE_SIZE&with_tag=true")"
    count="$(jq 'length' <<<"$body")"
    (( count == 0 )) && break
    jq -r '.[] | (.tags // [])[]?.name' <<<"$body"
    ((page++))
  done | awk 'NF' | sort -u
}

# ---------- Quay API ----------
quay_repo_exists() {
  local repo="$1"
  local code
  code="$(curl -s -o /dev/null -w '%{http_code}' \
    -H "Authorization: Bearer $QUAY_API_TOKEN" \
    "https://$QUAY_HOST/api/v1/repository/$QUAY_ORG/$repo")"
  [[ "$code" == "200" ]]
}

create_quay_repo() {
  local repo="$1"
  local payload
  payload="$(jq -nc \
    --arg ns "$QUAY_ORG" \
    --arg rp "$repo" \
    --arg vis "$QUAY_VISIBILITY" \
    '{namespace:$ns, repository:$rp, visibility:$vis, repo_kind:"image", description:"created by sync"}')"

  local resp body code
  resp="$(curl -sS -w '\n%{http_code}' -X POST "https://$QUAY_HOST/api/v1/repository" \
    -H "Authorization: Bearer $QUAY_API_TOKEN" \
    -H "Content-Type: application/json" \
    -d "$payload")"
  body="$(printf '%s' "$resp" | sed '$d')"
  code="$(printf '%s' "$resp" | tail -n1)"

  if [[ "$code" == "201" || "$code" == "200" || "$code" == "409" ]]; then
    return 0
  fi

  echo "Quay create repo failed (HTTP $code): $body" >&2
  return 1
}

ensure_quay_repo() {
  local repo="$1"

  if quay_repo_exists "$repo"; then
    log "Repo exists: $QUAY_ORG/$repo"
    return 0
  fi

  [[ -n "$QUAY_API_TOKEN" ]] || die "Repo $QUAY_ORG/$repo missing. Set QUAY_API_TOKEN to auto-create."

  if [[ "$DRY_RUN" == "true" ]]; then
    log "DRY-RUN: would create Quay repo $QUAY_ORG/$repo"
    return 0
  fi

  log "Creating Quay repo: $QUAY_ORG/$repo"
  create_quay_repo "$repo"
}

# ---------- Main ----------
while IFS= read -r repo; do
  [[ -z "$repo" ]] && continue

  dst_repo="$(repo_name_for_quay "$repo")"
  ensure_quay_repo "$dst_repo"

  while IFS= read -r tag; do
    [[ -z "$tag" ]] && continue
    src="$HARBOR_HOST/$repo:$tag"
    dst="$QUAY_HOST/$QUAY_ORG/$dst_repo:$tag"

    if [[ "$DRY_RUN" == "true" ]]; then
      log "DRY-RUN: $src -> $dst"
    else
      log "COPY: $src -> $dst"
      podman pull "$src"
      podman tag "$src" "$dst"
      podman push "$dst"
    fi
  done < <(get_tags_for_repo "$repo")

done < <(get_repositories)
```

### Run examples

Dry run:

```bash
HARBOR_USERNAME='...' HARBOR_PASSWORD='...' QUAY_API_TOKEN='...' DRY_RUN=true ./lib_copy.sh
```

Real run:

```bash
HARBOR_USERNAME='...' HARBOR_PASSWORD='...' QUAY_API_TOKEN='...' DRY_RUN=false ./lib_copy.sh
```

---

## 5) Quick Troubleshooting Reference

- `ErrImagePull` + `connection reset by peer` to Docker Hub CDN:
  - egress network policy/firewall path blocked
- SCC error (`runAsUser`/`fsGroup` invalid):
  - grant `anyuid` to service account or adapt security context to namespace UID range
- seccomp forbidden:
  - set `containerSecurityContext.seccompProfile: null` and `podSecurityContext.seccompProfile: null`
- Harbor proxy returns `500`:
  - check Harbor core/registry logs; often upstream Docker Hub access/rate issue
- Quay push fails with auth when repo missing:
  - create repo first or use admin API token in script to auto-create

