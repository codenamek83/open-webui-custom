# Open WebUI - Non-Root Custom Image Builder (GHCR)

## Objective
Build a hardened Open WebUI Docker image that:
- Tracks **upstream official releases**
- Applies minimal build modifications (non-root execution + frontend build memory patch)
- Preserves **upstream version tags exactly** and provides a **`:latest`** tag
- Produces **multi-platform images** (amd64, arm64)
- Runs **daily via GitHub Actions**
- Publishes to **GitHub Container Registry (GHCR)**

No fork required.

---

## Design Rules (Must Follow)

1. Source of truth:  
   `https://github.com/open-webui/open-webui`

2. Trigger:
   - Scheduled GitHub Actions (daily)
   - Push to `main` branch
   - Manual dispatch (`workflow_dispatch`)   

3. Build condition:
   - Only build if the latest upstream release tag does not already exist as an image tag in GHCR (or if triggered manually/via push).

4. Tagging strategy:
   - Mirror upstream release tags exactly.
   - Always update the `:latest` tag to point to the most recent release.
   - Tag with git commit SHA for traceability (`:sha-<commit>`).
   - Example outputs:
     - `ghcr.io/codenamek83/open-webui-custom:v0.5.1`
     - `ghcr.io/codenamek83/open-webui-custom:latest`
     - `ghcr.io/codenamek83/open-webui-custom:sha-a1b2c3d`

5. Minimal build modifications:
   - Run container as non-root using build args (`UID=1000`, `GID=1000`).
   - Increase Node.js build memory allocation (`--max-old-space-size=6144`) to prevent build-time OOM errors.
   - No feature extensions, code forks, or runtime behavior changes.

---

## Build Logic

### Step 1: Check GHCR for latest upstream tag
Use the GitHub API to fetch the latest release `tag_name` from `open-webui/open-webui`. Then use `docker manifest inspect` against GHCR to check if `ghcr.io/<owner>/open-webui-custom:<tag>` already exists. If it exists and the trigger is scheduled, the workflow skips building.

### Step 2: Checkout upstream source
Clone the official repository at the specific release tag.

### Step 3: Prepare and Build
1. **Patch**: Apply a build-time patch to the `Dockerfile` to increase the Node.js heap memory limit (`--max-old-space-size=6144`) to prevent OOM errors during the frontend build.
2. **Environment**: Initialize QEMU and Docker Buildx to enable multi-platform support.
3. **Build & Push**: Build the image for `linux/amd64` and `linux/arm64` using `docker/build-push-action@v6` with GHA caching enabled, then push directly to GHCR with the version tag, `:latest`, and `:sha-<commit>`.

---

## Manual Verification (Optional)
To verify the hardening of the resulting image, the following smoke tests can be run manually:

#### 1. Verify non-root execution
```bash
docker run --rm ghcr.io/codenamek83/open-webui-custom:latest id -u
```
*Expected: Must NOT return `0`.*

#### 2. Verify UID/GID correctness
```bash
docker run --rm ghcr.io/codenamek83/open-webui-custom:latest id
```
*Expected: uid=1000, gid=1000 (or configured values).*

#### 3. Verify writable data directory
```bash
docker run --rm ghcr.io/codenamek83/open-webui-custom:latest sh -c \
"touch /app/backend/data/test && ls -l /app/backend/data/test"
```
*Expected: Command must succeed.*

---

## GitHub Actions Workflow (Structure)

### Trigger
```yaml
on:
  schedule:
    - cron: "0 2 * * *"  # daily at 02:00 UTC
  push:
    branches:
      - main
  workflow_dispatch:     # manual trigger
```

### Required Steps
1. Checkout repository and normalize repository owner to lowercase.
2. Fetch latest upstream release tag using GitHub REST API.
3. Authenticate to GHCR (`docker/login-action@v3`).
4. Query GHCR with `docker manifest inspect` to evaluate if tag exists.
5. Determine build conditional execution (`should_run`).
6. Clean unnecessary directories (`/usr/share/dotnet`, etc.) to free runner space.
7. Clone upstream repository source at target release tag.
8. Patch `Dockerfile` (`--max-old-space-size=6144`).
9. Setup QEMU and Docker Buildx.
10. Build and push multi-platform images (`linux/amd64`, `linux/arm64`) to GHCR with GHA caching (`type=gha`).

---

## Constraints (Strict)
* No fork of upstream repository
* No modification beyond UID/GID build args and Node.js heap memory patch
* No tracking of main branch commits
* No auto-deployment logic
* No additional runtime configuration changes
* No feature extensions

---

## Outcome
A reproducible pipeline that:
* Tracks Open WebUI releases across multiple architectures.
* Produces a non-root hardened image.
* Maintains upstream version parity with an added `:latest` convenience tag.
* Requires zero manual intervention after setup.

---

## Implementation Notes & Troubleshooting
*(Keep the existing "Implementation Notes & Troubleshooting" section here)*