# Perses

UBI9-based container image for [Perses](https://github.com/rhobs/perses/tree/release-coo-1.5), built from Red Hat downstream source with the standalone web UI.

## Purpose

This image provides a standalone Perses dashboard service for users who need access outside the OpenShift console, with authentication configured directly in Perses, including OIDC.

## Image Details

- **Base Image**: UBI9 minimal (Red Hat Universal Base Image 9)
- **Source**: A pinned commit from `rhobs/perses`, currently on `release-coo-1.5`
- **Contents**: Perses server, `percli`, embedded React UI, and default plugins
- **Build Method**: Multi-stage build using UBI9 Node.js 22 and the Red Hat Go toolset. The UI is built before embedding assets in the Go binary; CGO and the downstream `strictfipsruntime` settings are preserved.
- **Runtime User**: UID 65534 with group 0; supports an arbitrary OpenShift UID in group 0

## Why Include the Standalone UI?

The downstream [Dockerfile.art](https://github.com/rhobs/perses/blob/2e43ebde874433d471da134fa13e1e8693cf20e8/Dockerfile.art) does not compile the React application. Without those assets, the server serves a placeholder page. This image builds and embeds the UI so dashboards can be accessed through Perses's own endpoint.

## Updating

To update to a new version of Perses:

1. Update `PERSES_COMMIT` in the Dockerfile to the desired commit from the downstream branch.
2. Set `PERSES_VERSION` to the value in that commit's `VERSION` file. The build checks that they match.
3. Update the UBI base image digests as needed. Keep Node.js compatible with `ui/.nvmrc` and the Red Hat Go toolset compatible with `go.mod` and `strictfipsruntime`.
4. Build from the repository root with `docker build -t perses-ui:local perses/` and verify the UI, API, and plugins.

UI dependencies and default plugin versions follow the pinned source's `ui/package-lock.json` and `scripts/plugin/plugin.yaml`.

## Usage

The image serves Perses on port 8080 and reads configuration from `/etc/perses/config.yaml`. Mount the deployment's configuration there, including OIDC settings where required. The bundled example configuration does not enable authentication.

Data is stored in `/perses`; mount a volume there for persistence.
