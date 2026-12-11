# Choose where to pull images

New installations default to **Docker Hub**. Offer GHCR as an explicit option.
Keep an existing installation's source across retries, recreation and upgrades,
unless the user requests a change. Record the source, namespace, version,
platform and actual image digests with the deployment configuration.

| Source | Service repositories | All-in-One |
| --- | --- | --- |
| Docker Hub (default) | `docker.io/antaivision/{frontend,backend,ingest-gateway,diagnosis,data-backend}` | `docker.io/antaivision/all-in-one` |
| GHCR | `ghcr.io/antgroup/ai-vision/{frontend,backend,ingest-gateway,diagnosis,data-backend}` | `ghcr.io/antgroup/ai-vision/all-in-one` |
| Verified local bundle | Preserve its explicit local image references | `--from-dir` loads the matching Release archive |

The initial Docker Hub mirror targets **v0.7.1**. Check your version at the
selected registry before installing. Keep the separate official Docker Hub
pins for OceanBase CE and seekdb. Fetch the product manifest and CLI from
`antgroup/ai-vision` Releases for either image source.

## All-in-One

Use this Skill's bundled `scripts/install-all-in-one.py` for registry selection.
The installer attached to an older Release may support archives only. Set
`installer` to the absolute path of the bundled script and choose an exact tag:

```sh
python3 "$installer" --tag v0.7.1 --image-source dockerhub
# Explicit alternative, after choosing GHCR:
python3 "$installer" --tag v0.7.1 --image-source ghcr
```

The installer verifies the platform and image config against the checksummed
Release manifests after pulling. A moved or incorrect version tag fails this
check. Pass `--image-source dockerhub` to select the Skill's default. The
standalone installer uses Release archives when the source flag is omitted.
A registry source with `--from-dir` uses that directory's verified metadata
and pulls the image. `--image-reference` can pin the selected repository's exact
registry digest for a maintainer trial.

## Distributed Docker, Compose and Kubernetes

First follow [Release asset verification](prerequisites.md#resolve-the-version-and-download-matching-assets).
Keep the original manifest and checksum-verified vars unchanged. Set `selector`
to this Skill's bundled `scripts/image-source.py`, then generate the image
overrides in a new private file:

```sh
python3 "$selector" --manifest ./release-manifest.json \
  --source dockerhub --check --output ./image-source.vars.yaml
```

Use `--source ghcr` for GHCR. If a maintainer has provided another official
Docker Hub namespace, pass `--dockerhub-namespace NAME` here and to the
All-in-One installer. Do not substitute an unrelated public mirror.

With `--check`, the helper reads all five public image indexes over HTTPS and
checks their bytes against the expected digests before writing output. This
requires network access to the registry. The file is a JSON mapping that the
CLI can read as YAML. Merge these image values
into the deployment's private vars file, replacing **both** legacy and role
aliases. Keep credentials, datastore settings, history bounds and
`AIVISION_RELEASE_MANIFEST_BASE64`. Use that private file with the original
`aiv gauge` and `aiv cast` selectors or target-specific lifecycle commands.

For `aiv release prepare`, first verify its original official GHCR files, then
apply these source overrides to the prepared private deployment configuration
and its `--var` values used by both gauge and cast. The released CLI's generated
commands contain higher-priority GHCR pins, so replace those too when using
Docker Hub. Keep the original manifest as release provenance.

Run the public index check on any machine with Python and network access to the
selected registry. It uses anonymous access and does not need Docker. Verify
that the images support the deployment host or node architecture. For a new
deployment with public Docker Hub images, set `IMAGE_AUTH: anonymous` in the
private Kubernetes vars file. The released CLI's automatic public-image
detection recognizes GHCR. If the cluster needs Docker Hub authentication,
configure its existing Docker Hub pull Secret with `IMAGE_PULL_SECRET` and
use `IMAGE_AUTH: auto`.

## Access failures

Check the exact selected reference first. Public images should be usable
without login. If Docker Hub requires authentication for the user's access or
rate limit, use `docker login` with their own Docker account. For restricted
GHCR images use `docker login ghcr.io` with authorized package-read credentials.
For authenticated access, generate the same immutable references without
`--check` and verify them with `docker pull` on the authenticated deployment
host or with the target cluster's pull credentials.
Never request the maintainer's synchronization token for an ordinary installation.
Report missing tags, unavailable architectures, network failures and digest
mismatches separately. Offer another source explicitly; preserve the version.
