# Prerequisites

Shared prerequisites for the [`aivision-deploy`](../SKILL.md) skill. Select the
deployment target first, then check only the tools required for that target.
The CLI is also usable manually; installing or deploying with `aiv` does not
require this Skill.

The standard product release uses the ordinary CLI and source-compatible
images. An existing native-only CLI requires matching native variables and
images, and rejects standalone `--compose-file`. Check compatibility before
changing an existing installation's runtime or CLI.

## Requirements by target

| Requirement | Needed when |
| --- | --- |
| `aiv` CLI | Default Docker, optional guarded Compose and fixed Kubernetes deployment; native Compose inspection can run without it. Check installed path, version and required commands before use. |
| Docker Compose 2.27+ | Optional Compose on Linux/macOS; Go aiv controls native Compose without host Python or an extra control script. Keep complete matching deployment assets. |
| Running Docker daemon | Docker deployment, or creating a local Kubernetes cluster with the Docker-backed kind recipe. An existing Kubernetes cluster does not require a local Docker daemon. |
| `kubectl` and a prepared cluster | Kubernetes deployment. Confirm the actual context, permissions, StorageClass, and target resources in the [Kubernetes guide](https://aivision.mintlify.site/en/deployment/kubernetes). |
| `curl` and `jq` | Discover and verify a versioned distributed Release from the public product repository. Reuse an installed compatible CLI when available. |
| Image registry authentication | Only for images that require it. GitHub Release access and container image access are separate permissions. |
| CPU, memory, and storage | According to the selected target and datastore. Reusing OceanBase CE or seekdb removes the bundled datastore requirement, not the resources needed by the remaining services. |
| Network access | Whenever CLI assets, images, or dependencies must be downloaded or refreshed, including retries and upgrades. Do not assume only the first `cast` needs network access. |

Check the chosen release for CLI availability and deployment qualification.
Verify the exact service and datastore image indexes for the Docker or
Kubernetes host platform. The Quickstart SDK demo, source builds and coding
Agent integrations can have additional client requirements.

A public image can remove the image-pull authentication step. It does not remove
database, Kubernetes, TLS, or other credentials required by the chosen environment.

Helm is planned but currently unavailable for the product. A Helm client is not a
prerequisite for this Skill's Kubernetes flow, and a source CLI build does not
provide a Chart. See the [Helm status and boundaries](kubernetes.md#helm-status).

For the Docker target only, check the daemon:

```bash
docker --version
docker info
```

For an existing Kubernetes cluster, check `kubectl` and the intended context
instead. Run the target-specific `aiv gauge` once the relevant tools and
configuration are available; a bare `aiv gauge` checks the Docker target.

### Product Compose and new source capabilities

Optional Compose requires matching aiv, Docker and Compose2.27+ on Linux/macOS.
It uses Go to call native Compose, without host Python or an extra control file.
Native delivery images provide their bootstrap executables with
`NATIVE_PYTHON_RUNTIME: "true"`; older Python-based images retain their matching
runtime mode. Default Docker stays the supported Go runtime and does not gain
a Compose prerequisite.

Use explicit --target compose on every CLI operation. With ordinary source CLI
builds only, existing files use
--compose-file absolute.yaml and --compose-env-file actual.env (default .env,
/dev/null for resolved exports), without namespace/workdir/vars/blueprint options.
Native config --quiet/ps/logs pin the original project name, absolute file and env.
Guarded mutations retain identity/ownership, locks, isolated seekdb init, init-job
reruns and exit/OOM-before-deletion checks; bare up/down is not an established
equivalent. See [the Compose reference](docker.md#product-compose-source-version).

Use matching images with backend/diagnosis SQL readiness, organization-file and
bootstrap support, gateway/data-backend native --ready and bounded shutdown.
Do not infer CLI target support or image compatibility from OB_BACKEND, dev tags
or source merges. The earlier controller matrix does not qualify the Go path;
record exact new combinations. If the selected Release lacks the required
capabilities, report the missing compatible Release. Image builds and publication
are owned by the product repository.

The gateway's default `healthcheck` checks local pprof within two seconds.
`healthcheck --ready` runs three checks, each with a two-second timeout, under
an eight-second CLI/Compose budget or ten-second Kubernetes readiness budget.
The local liveness command is not a substitute for readiness or authenticated
telemetry readback.
The data-backend `/api/v1/ready` must execute telemetry-store `SELECT 1` within
one second, returning HTTP 503 on database failure. Plain `/api/v1/health` and
native `healthcheck` without `--ready` remain liveness only. Reject an older
image returning HTTP 404 instead of falling back to its health endpoint.

Source CLI builds additionally require Python 3 for the asset freshness check.
After editing authoritative assets, run `make assets` in `aivision-cli/`, then
`make build`; normal builds check the committed generated files without changing them.

## Native Agent client runtime

Use the server's integration instructions to determine which installer and
runtime the selected Agent supports on its own machine. A matching CLI
binary establishes client command availability. Also verify the backend can
serve the right installer and that the Agent's runtime meets its prerequisites.

A native Linux x64 installer requires glibc 2.35 or later. Check from the Agent
machine:

```bash
getconf GNU_LIBC_VERSION
```

A glibc error means the selected native client runtime is incompatible. For a
source-compatible installer, follow the Python and other requirements shown
in that integration guide. Verify the first Trace from the actual Agent.

## Find the CLI before installing

An installed CLI may be missing from the current shell's `PATH`. Check the
default installation directory before downloading again:

```bash
if ! command -v aiv >/dev/null 2>&1 && [ -x "$HOME/.local/bin/aiv" ]; then
  export PATH="$HOME/.local/bin:$PATH"
fi
command -v aiv
```

If a custom install directory is known, add that directory to `PATH` instead.
For a runnable CLI, check the capabilities required by the selected target:

```bash
aiv --version
aiv cast --help
aiv status --help
aiv logs --help
```

Before treating this CLI as ready, complete [durable PATH setup](#finish-durable-path-setup)
and its fresh-shell checks. Check that the help includes the selectors used by the recipe, such as
`--namespace`, `--workdir` and `--vars-file`; Kubernetes also needs `cast`'s
`--target kubernetes` support. Help may print these flags with a single dash.
Before Agent onboarding, check `aiv connect --help` on the Agent machine as
described in [the Docker reference](docker.md#agent-machine-onboarding).
A printed version alone does not prove these capabilities. An unknown command
or missing required flag needs a compatible published Release via the
installation section below; preserve existing deployment state and profiles,
then repeat the path, version and help checks before continuing. A CLI that
cannot start needs its actual platform/runtime error resolved.

## Resolve the version and download matching assets

Use the [channel choice](../SKILL.md#choose-a-release-channel) and record the
Linux deployment platform separately from the CLI and Agent client platforms.
Read the Docker daemon architecture with
`docker version --format '{{.Server.Os}}/{{.Server.Arch}}'`. For Kubernetes,
check the nodes that can run the workloads in the selected context.

| Choice | Resolve before changing an installation |
| --- | --- |
| Release (default) | Start with the [latest stable Release](https://github.com/antgroup/ai-vision/releases/latest) and use its exact `vX.Y.Z` tag. |
| Daily | Find a compatible published `vX.Y.Z-daily.YYYYMMDD[.N]` prerelease in [AI Vision Releases](https://github.com/antgroup/ai-vision/releases). The [Daily pointer](https://github.com/antgroup/ai-vision/releases/tag/daily) can identify a versioned release. |
| RC | Set `AIV_TAG` to the exact published formal prerelease, such as `vX.Y.Z-rc.N`. Confirm that the versioned Release is a prerelease and its manifest identifies channel `rc`. |
| Explicit version or retry | Inspect the exact official tag or reuse the recorded selection. Resolve a missing asset, unavailable publication or unsupported target before deployment. |

Use [bundled CLI discovery](install-cli.md#discover-a-published-cli) to check the
CLI host's package from the same release. Check the exact service and datastore
image indexes for the deployment host. The official manifest's
`required_artifact_smoke` records the qualified Docker combinations. CLI
availability or an image architecture alone does not prove deployment
acceptance for that target. If the required release is missing, report that
status. For a separately authorized source deployment, use the
[source build path](#source-build-identity-and-verification).

Set `AIV_RELEASE_TAG` to the selected versioned tag. Use
`AIV_IMAGE_VARS=release-images.vars.yaml` for OceanBase CE or
`AIV_IMAGE_VARS=release-seekdb.vars.yaml` for Docker/Compose with seekdb. For
Kubernetes, use the CE asset as explained in the [Kubernetes recipe](kubernetes.md).
Download into an empty temporary directory and verify the two selected files.

```bash
: "${AIV_RELEASE_TAG:?Set the verified versioned product tag}"
: "${AIV_IMAGE_VARS:?Choose one of the two datastore vars files}"
AIV_WORKDIR=$(mktemp -d)
(
  cd "$AIV_WORKDIR" || exit
  base="https://github.com/antgroup/ai-vision/releases/download/$AIV_RELEASE_TAG"
  for asset in SHA256SUMS release-manifest.json "$AIV_IMAGE_VARS"; do
    curl -q --fail --silent --show-error --location --proto '=https' \
      --proto-redir '=https' "$base/$asset" --output "$asset" || exit
  done
  awk -v vars="$AIV_IMAGE_VARS" '
    $2 == vars || $2 == "release-manifest.json" { print; seen[$2]++ }
    END { if (seen[vars] != 1 || seen["release-manifest.json"] != 1) exit 1 }
  ' SHA256SUMS > SHA256SUMS.selected &&
  if command -v sha256sum >/dev/null 2>&1; then
    sha256sum -c SHA256SUMS.selected
  else
    shasum -a 256 -c SHA256SUMS.selected
  fi
)
```

Compare the verified manifest's `source_repository`, `release_tag`,
`product_version` and `channel` with CLI discovery. Verify all five vars
image pins against `images`, the bundled datastore against `databases`, and
`AIVISION_RELEASE_MANIFEST_BASE64` against the same manifest. The standard
product service images are pinned under `ghcr.io/antgroup/ai-vision/`.
Keep the verified manifest and vars in the private deployment directory.

Select the runtime image source using [image source selection](image-source.md).
Docker Hub is the default for a new installation. Its mirrors keep the same
digests; apply the generated image overrides to the private deployment vars
after verifying the original GHCR-based release files. Preserve the original
manifest and database pins.

For managed Docker/Compose use the chosen datastore asset and preserve its
matching database selector and digest. For an external datastore, keep
`OB_MANAGED: "false"` and the existing connection settings and database image
policy. Kubernetes uses its own Operator-compatible datastore settings.

### Verify an unpublished Actions candidate

For an explicitly selected maintainer trial, use the
[product candidate instructions](https://github.com/antgroup/ai-vision/blob/HEAD/docs/deployment/en/dev-image-release.md#download-and-deploy-the-tested-combination).
Verify the exact run and attempt, its frozen acceptance, the asset checksums,
and the matching service and database image digests before deploying. Use the
same build identity when reporting the result.

## Install or upgrade the CLI when needed

Keep an installed CLI that matches the selected build and required capabilities.
Otherwise use [CLI discovery and installation](install-cli.md#discover-a-published-cli)
for the recorded version and CLI host platform, then verify `aiv --version` and
the required `--help` commands. Check [Agent client requirements](#native-agent-client-runtime)
on the machine that will run the integration. Finish the durable PATH setup
before running lifecycle commands.

### Finish durable PATH setup

The CLI must remain directly usable after this task ends. Keep it at
`$HOME/.local/bin/aiv` or the user's chosen permanent installation directory;
do not leave the sole binary in a download directory or task-local `tools/`.
Current source installers configure supported Bash/zsh startup files by default
and offer `--no-modify-path`; existing published installers may only print an
export command. Do not assume a published installer has the source feature or
pass a new option until its help confirms support. Manual archive/source installs
and older installers still need the fallback below.

For the default directory, use the actual selected shell. This adds the literal
PATH line only when missing and preserves other startup-file content:

```sh
AIV_PATH_LINE='export PATH="$HOME/.local/bin:$PATH"'
aiv_add_path_line() {
  [ -f "$1" ] || touch "$1"
  if ! grep -Fqx "$AIV_PATH_LINE" "$1"; then
    printf '\n%s\n' "$AIV_PATH_LINE" >> "$1"
  fi
}
case "${SHELL##*/}" in
  zsh)
    mkdir -p "${ZDOTDIR:-$HOME}"
    aiv_add_path_line "${ZDOTDIR:-$HOME}/.zshrc"
    ;;
  bash)
    aiv_add_path_line "$HOME/.bashrc"
    AIV_LOGIN_FILE="$HOME/.bash_profile"
    for AIV_CANDIDATE in "$HOME/.bash_profile" "$HOME/.bash_login" "$HOME/.profile"; do
      if [ -f "$AIV_CANDIDATE" ]; then
        AIV_LOGIN_FILE="$AIV_CANDIDATE"
        break
      fi
    done
    aiv_add_path_line "$AIV_LOGIN_FILE"
    ;;
  *) printf '%s\n' 'Configure PATH in the actual shell startup file before continuing.' >&2 ;;
esac
unset -f aiv_add_path_line
export PATH="$HOME/.local/bin:$PATH"
command -v aiv
aiv --version
```

For a custom directory, write its safely shell-quoted literal PATH entry instead;
do not copy unescaped path text into executable shell syntax. For another shell,
use its native PATH syntax and actual startup files. If the user explicitly
declines startup-file changes, preserve that choice and report manual setup as
pending rather than claiming fresh-terminal readiness.

Verify a new supported shell without the task's exported PATH. Use the confirmed
Bash/zsh executable in `$SHELL` (not an unrelated login-shell setting), and test
both interactive non-login and login startup:

```sh
env PATH=/usr/bin:/bin:/usr/sbin:/sbin "$SHELL" -ic 'command -v aiv && aiv --version'
env PATH=/usr/bin:/bin:/usr/sbin:/sbin "$SHELL" -lic 'command -v aiv && aiv --version'
```

Both must resolve the intended stable binary and selected version. Also repeat
`command -v aiv` and `aiv --version` in a newly opened terminal when available.
A successful current-shell export alone is insufficient. Fix conflicting PATH
resets or an older binary earlier in PATH before deployment completion.

For an existing Docker/Compose upgrade, first preserve the old configuration and
restore set using the [upgrade workflow](upgrade.md#prepare-and-run-the-upgrade).
For CLI-managed Docker or Compose, check the saved configuration against the live
installation and supply a separate overlay containing only the five service digests
and the target manifest. Later casts may have rotated credentials or changed ports
since a private vars file was written. Compare that file privately. Keep effective
database settings, volumes and history start from the verified deployment state.
Reconcile higher-priority `AIV_VAR_*` or `--var` image overrides. Use one
`--vars-file` pointing to the six-key overlay and retain it privately with mode `600`.

A failed download or verification is a blocker for using that asset. The
temporary directory is not the deployment directory; retain the verified
manifest and vars before removing it. Use the installation guide to keep
`~/.local/bin` in the shell's startup files and complete the fresh-shell checks
above before reporting a finished installation.

### Check published seekdb support

For seekdb, confirm the selected Release includes `OB_BACKEND` support. If it
does not, report the missing compatible Release. CLI platform support does not prove native datastore image
support: verify that the exact upstream seekdb index in the selected manifest
has a native child for the Docker daemon. Do not substitute an emulated image,
a mutable tag or a source build when the selected release lacks that child.

### Source build identity and verification

Use the [official source-build instructions](https://github.com/antgroup/ai-vision/tree/HEAD/aivision-cli#source-build-pointing-at-a-different-repo-or-branch)
for an explicitly requested source deployment or local validation. Build the
CLI, deployment assets and owned images from the selected checkout; do not replace that request with a published CLI or rolling image.
Keep local image references explicit and use `IMAGE_PULL=missing` when they are
not published. Record the actual source revision, dirty state and source-diff
hash alongside image IDs; an uncommitted merge is not a clean published version.

Root `VERSION` supplies `aiv --version` for `make build`. For each owned image
(`aivision-fe`, `aivision-be`, `antcollector-gw`, `agentlens`), generate build
metadata from that same checkout with
`python3 scripts/build/build_info.py --component COMPONENT --channel dev --format base64`
and pass it as `AIVISION_BUILD_INFO_BASE64` to its standard Dockerfile. Retain the
decoded metadata as non-secret build evidence. The generator records the actual
HEAD and dirty state; do not label a dirty local build as stable, RC or Daily.
Direct Docker builds without metadata report unknown identity.

After deployment, compare `/api/v1/version` and **Help → Versions and updates** (`/about`, labeled **About** in older builds) with
that evidence. Native backend images provide build info at
`/etc/aivision/build-info.json`; Python-based source images may use
`/app/aivision_backend/build-info.json`. Check gateway and diagnosis build info at
`/etc/aivision/build-info.json`, and the frontend's compiled identity shown in
About. Verify the four owned component names, source/build IDs, version, channel
and dirty state, plus the actual runtime image IDs. Record the external SigNoz
source/image provenance separately. These checks supplement health, telemetry,
retained-data and lifecycle verification; they do not replace them.

Without a verified installed release manifest, the product release remains
unknown even when component build details are present. Do not fabricate
`AIVISION_RELEASE_MANIFEST_BASE64` to make a local run appear published. Consult
the [bundled release identity guidance](operations.md#release-and-build-identity)
for reused-build identity and update-check behavior.

## Image access for Docker

For published builds, verify all five digest references at the
[selected image source](image-source.md#distributed-docker-compose-and-kubernetes).
For a backend pull check, set `AIV_BE_IMAGE` to that source's pinned backend image:

```bash
docker pull "$AIV_BE_IMAGE"
```

For local source images, use `docker image inspect` on the recorded local image
instead of pulling an unpublished reference.

Only an authentication or authorization response such as `denied` or
`unauthorized` calls for checking image access and logging in. A timeout, DNS or
TLS error, missing manifest/tag, or lack of disk space needs its own fix; do not
append `|| docker login` to the pull command. A successful pull verifies access
to that image and tag, not every image used by the deployment.

For a Docker Hub authentication failure or anonymous rate limit, the operator can
run `docker login` with their own Docker ID and token. For restricted GHCR images,
the operator replaces `YOUR_GITHUB_USERNAME` with their GitHub username and runs:

```bash
docker login ghcr.io -u YOUR_GITHUB_USERNAME
```

Enter a GitHub personal access token (classic) with `read:packages` and access
to the requested package at the password prompt. A GitHub account password is
not a registry token. GitHub CLI login is not a substitute for this registry
login. Create the token in the operator's GitHub settings and grant only the
required package access, including organization authorization where required.
Do not assume repository read access also grants package access.

## Image access for Kubernetes

Image pulls happen inside the selected cluster. A Docker login on the local
machine alone does not configure cluster image access.

- If all requested images are anonymously accessible, add
  `--var IMAGE_AUTH=anonymous` to the Kubernetes command. This skips the pull
  credential flow; other deployment credentials still depend on the environment.
- For restricted images, use an existing `kubernetes.io/dockerconfigjson` Secret
  in the deployment namespace with `--var IMAGE_PULL_SECRET=YOUR_SECRET_NAME`.
  The Secret must contain credentials for the selected registry.
  For GHCR, the interactive GHCR username and PAT prompts are also available.
- Non-interactive credential provisioning uses the documented
  `AIV_GHCR_USERNAME` / `AIV_GHCR_TOKEN` environment variables or an existing pull
  Secret. Follow the operator's approved secret-management path; do not place a
  real token in a sample command, script, or chat.

See the [Kubernetes deployment guide](https://aivision.mintlify.site/en/deployment/kubernetes)
for complete commands and the supported configuration. An explicit
`IMAGE_AUTH=anonymous` clears the saved pull-secret reference; choose the mode
for the actual images rather than combining it with a restricted-image Secret.

## Secrets

Do not print, commit, or request credentials in chat. Let the operator enter
values at the appropriate CLI secret prompt or provision them through their
approved secret manager. Release download authentication, image-pull
credentials, database access, and AI Vision application sign-in serve different
purposes; verify each only when the selected task requires it.
