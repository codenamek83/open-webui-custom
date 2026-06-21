# Open WebUI - Non-Root Custom Image Builder (GHCR)

## Objective
Build a hardened Open WebUI Docker image that:
- Tracks **upstream official releases**
- Applies **only one modification: run as non-root user**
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

3. Build condition:
   - Only build if **latest upstream release tag differs from last built tag**

4. Tagging strategy:
   - Mirror upstream release tags exactly.
   - Always update the `:latest` tag to point to the most recent release.
   - Example:
     - upstream: `v0.5.1`
     - output: `ghcr.io/codenamek83/open-webui-custom:v0.5.1`
     - output: `ghcr.io/codenamek83/open-webui-custom:latest`

5. Only change applied:
   - Run container as non-root using build args:
     - `UID=1000`
     - `GID=1000`

6. No additional features, patches, or modifications.

---

## Build Logic

### Step 1: Fetch latest upstream release tag
Use GitHub API to extract `tag_name` from the latest release. Compare this with the `LAST_BUILT_TAG` stored in `state/last_tag.txt`. If they match, the workflow exits.

### Step 2: Checkout upstream source
Clone the official repository at the specific release tag.

### Step 3: Prepare and Build
1. **Patch**: Apply a build-time patch to the `Dockerfile` to increase the Node.js heap memory limit (`--max-old-space-size=4096`) to prevent OOM errors during the frontend build.
2. **Environment**: Initialize QEMU and Docker Buildx to enable multi-platform support.
3. **Build & Push**: Build the image for `linux/amd64` and `linux/arm64` and push directly to GHCR with both the version tag and the `:latest` tag.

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
    - cron: "0 2 * * *"  # daily
  workflow_dispatch:    # manual trigger
```

### Required Steps
1. Maximize runner disk space (remove unnecessary SDKs).
2. Fetch and compare latest release tag.
3. Checkout upstream source.
4. Patch `Dockerfile` for memory limits.
5. Setup QEMU and Buildx.
6. Build and Push multi-platform image to GHCR.
7. Update `state/last_tag.txt`.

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
* Tracks Open WebUI releases across multiple architectures.
* Produces a non-root hardened image.
* Maintains upstream version parity with an added `:latest` convenience tag.
* Requires zero manual intervention after setup.

---

## Implementation Notes & Troubleshooting
*(Keep the existing "Implementation Notes & Troubleshooting" section here)*