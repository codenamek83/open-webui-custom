# Open WebUI - Non-Root Custom Image Builder (GHCR)

## Objective
Build a hardened Open WebUI Docker image that:
- Tracks **upstream official releases**
- Applies **only one modification: run as non-root user**
- Preserves **upstream version tags exactly**
- Runs **daily via GitHub Actions**
- Publishes to **GitHub Container Registry (GHCR)**

No fork required.

---

## Design Rules (Must Follow)

1. Source of truth:  
   `https://github.com/open-webui/open-webui`

2. Trigger:
   - Scheduled GitHub Actions (daily)

3. Build condition:
   - Only build if **latest upstream release tag differs from last built tag**

4. Tagging strategy:
   - Mirror upstream release tags exactly
   - Example:
     - upstream: `v0.5.1`
     - output: `ghcr.io/codenamek83/open-webui-custom:v0.5.1`

5. Only change applied:
   - Run container as non-root using build args:
     - `UID=1000`
     - `GID=1000`

6. No additional features, patches, or modifications.

---

## Build Logic

### Step 1: Fetch latest upstream release tag

Use GitHub API:
```

GET [https://api.github.com/repos/open-webui/open-webui/releases/latest](https://api.github.com/repos/open-webui/open-webui/releases/latest)

````

Extract:
- `tag_name`

Store this as:
- `UPSTREAM_TAG`

Compare with stored value:
- `LAST_BUILT_TAG`

If equal → exit workflow  
If different → proceed build

---

### Step 2: Checkout upstream source

Checkout repository at release tag:

```bash
git clone https://github.com/open-webui/open-webui.git
cd open-webui
git checkout ${UPSTREAM_TAG}
````

---

### Step 3: Build Docker image (only modification = UID/GID)

```bash
docker build \
  --build-arg UID=1000 \
  --build-arg GID=1000 \
  -t ghcr.io/codenamek83/open-webui-custom:${UPSTREAM_TAG} \
  .
```

---

### Step 4: Smoke tests (mandatory)

Run locally in CI:

#### 4.1 Verify non-root execution

```bash
docker run --rm ghcr.io/codenamek83/open-webui-custom:${UPSTREAM_TAG} id -u
```

Must NOT return:

```
0
```

#### 4.2 Verify UID/GID correctness

```bash
docker run --rm ghcr.io/codenamek83/open-webui-custom:${UPSTREAM_TAG} id
```

Expected:

* uid ≠ 0
* gid ≈ 1000 (or configured value)

#### 4.3 Verify writable data directory

```bash
docker run --rm ghcr.io/codenamek83/open-webui-custom:${UPSTREAM_TAG} sh -c \
"touch /app/backend/data/test && ls -l /app/backend/data/test"
```

Must succeed.

If any test fails → stop workflow.

---

### Step 5: Push to GHCR

Authenticate using GitHub Actions token.

Push:

```bash
docker push ghcr.io/codenamek83/open-webui-custom:${UPSTREAM_TAG}
```

---

### Step 6: Persist last built version

Store:

```
LAST_BUILT_TAG = UPSTREAM_TAG
```

Options:

* GitHub Actions cache
* small file in repo (`state/last_tag.txt`)
* GitHub artifact

---

## GitHub Actions Workflow (Structure)

### Trigger

```yaml
on:
  schedule:
    - cron: "0 2 * * *"  # daily
```

---

### Required Steps

1. Get latest release tag
2. Compare with stored tag
3. Exit if unchanged
4. Checkout upstream release
5. Build image with UID/GID
6. Run smoke tests
7. Push to GHCR
8. Update stored tag

---

## Constraints (Strict)

* No fork of upstream repository
* No modification beyond UID/GID build args
* No tracking of main branch commits
* No auto-deployment logic
* No additional runtime configuration changes
* No feature extensions

---

## Outcome

A reproducible pipeline that:

* Tracks Open WebUI releases
* Produces a non-root hardened image
* Maintains upstream version parity
* Requires zero manual intervention after setup

---

## Implementation Notes & Troubleshooting

During the implementation of this pipeline, the following environmental blockers were identified and resolved. These steps are mandatory for the workflow to succeed on standard GitHub Actions runners.

### 1. Node.js Heap Memory Limit (OOM)
**Issue:** The `npm run build` step in the upstream Dockerfile frequently fails with `FATAL ERROR: Reached heap limit Allocation failed - JavaScript heap out of memory` due to the resource-intensive nature of the SvelteKit/Vite build.
**Solution:** A build-time patch must be applied to the `Dockerfile` before building. 
- **Action:** Use `sed` to uncomment the `ENV NODE_OPTIONS="--max-old-space-size=4096"` line.

### 2. Docker Buildx Image Resolution
**Issue:** When using `docker/build-push-action` with `push: false` for smoke testing, the image remains in the BuildKit internal cache and is not available to the local Docker daemon, resulting in a `manifest unknown` error during `docker run`.
**Solution:** The image must be explicitly exported from the builder to the local daemon.
- **Action:** Set `load: true` in the `docker/build-push-action` configuration.

### 3. Runner Disk Space Exhaustion
**Issue:** Because the Open WebUI image is very large (~4.5GB+), the process of exporting and loading the image (`load: true`) creates temporary tarballs that exceed the available disk space of the standard `ubuntu-latest` runner, causing a `no space left on device` error.
**Solution:** Maximize available disk space by removing unnecessary pre-installed software from the runner.
- **Action:** Execute a cleanup step to remove `/usr/share/dotnet`, `/usr/local/lib/android-sdk`, and other heavy default toolsets before starting the build.