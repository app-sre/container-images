# Perses with standalone UI

Builds Perses and `percli` from the Red Hat downstream [rhobs/perses](https://github.com/rhobs/perses/tree/release-coo-1.5) source, including the standalone React UI and bundled plugins.

`PERSES_COMMIT` pins the source from `release-coo-1.5`; `PERSES_VERSION` matches that commit's `VERSION` file. Update both together. Base images are pinned by digest.

The build follows the downstream [Dockerfile.art](https://github.com/rhobs/perses/blob/2e43ebde874433d471da134fa13e1e8693cf20e8/Dockerfile.art), with these changes:

- Build the UI with UBI 9 Node.js 22 and the committed npm lockfile before generating and embedding assets in the Go binary.
- Use publicly accessible UBI 9 Go and runtime images in place of OpenShift CI images. Keep CGO and `strictfipsruntime`, and disable automatic Go toolchain downloads so the Red Hat toolchain is used.
- Make CSS font URLs relative, because the backend substitutes its path prefix only in HTML and JavaScript.
- Fail the build if UI assets or bundled plugin archives are missing.

This is an AppSRE-built image based on Red Hat source and UBI, not the Red Hat-published COO image.

## Local build

From the repository root:

```sh
docker build -t perses-ui:local perses/
docker run --rm -p 127.0.0.1:8080:8080 perses-ui:local
```

The image runs as UID 65534 with group 0 and also supports an arbitrary UID in group 0. The standalone UI is available at `http://localhost:8080`. The default configuration stores data in `/perses`; mount a volume there for persistence. Supply the deployment's configuration at `/etc/perses/config.yaml`, including OIDC settings where required. The example configuration does not enable authentication.

## Konflux

The PR and push pipelines follow the existing multi-architecture pipeline pattern. Before they can run, onboard the `perses-master` component and its `build-pipeline-perses-master` service account in the `container-images-master` application, and configure the release destination in [konflux-release-data](https://gitlab.cee.redhat.com/releng/konflux-release-data/-/tree/main/tenants-config/cluster/stone-prd-rh01/tenants/app-sre-tenant/container-images).

Adding this image does not change any deployment. Configure the intended Perses instance to use the published image separately.
