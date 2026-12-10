ARG PERSES_COMMIT=2e43ebde874433d471da134fa13e1e8693cf20e8
ARG PERSES_VERSION=0.53.1

FROM registry.access.redhat.com/ubi9/nodejs-22@sha256:8cc8af4d497bcd79cffc2bb62f306f9a9556ab0239720c2240b8d1dfbbd8a188 AS source
ARG PERSES_COMMIT
ARG PERSES_VERSION
USER 0
WORKDIR /app
RUN git init . && \
    git remote add origin https://github.com/rhobs/perses.git && \
    git fetch --depth 1 origin ${PERSES_COMMIT} && \
    git checkout --detach FETCH_HEAD && \
    test "$(git rev-parse HEAD)" = "${PERSES_COMMIT}" && \
    test "$(cat VERSION)" = "${PERSES_VERSION}"

FROM source AS ui-builder
WORKDIR /app/ui
RUN npm ci --include=dev --no-audit --no-fund && npm run build
# The server rewrites the prefix in HTML/JS only; CSS assets must stay relative.
RUN find app/dist -name '*.css' -exec sed -i 's|PREFIX_PATH_PLACEHOLDER/||g' {} +
# Refuse to embed the fallback page generated when the UI has not been built.
RUN test -s app/dist/index.html && \
    test -s app/dist/favicon.ico && \
    grep -q '<script' app/dist/index.html && \
    test -n "$(find app/dist -type f -name '*.js' -print -quit)"

FROM registry.access.redhat.com/ubi9/go-toolset@sha256:831fdebca4c476fd1346372cb956d3080f9b6f438100c49f88088791dd3f5b92 AS builder
ARG PERSES_COMMIT
ARG PERSES_VERSION
USER 0
RUN dnf install -y --setopt=tsflags=nodocs mailcap && \
    dnf clean all && rm -rf /var/cache/dnf
WORKDIR /app
COPY --from=source /app .
COPY --from=ui-builder /app/ui/app/dist ui/app/dist
# Keep the downstream CGO/FIPS build settings and the Red Hat Go toolchain.
ENV GOFLAGS=-mod=readonly \
    CGO_ENABLED=1 \
    GOEXPERIMENT=strictfipsruntime \
    GOTOOLCHAIN=local
RUN go mod download
RUN mkdir /plugins && make generate && \
    test "$(find plugins-archive -name '*.tar.gz' | wc -l)" -eq "$(grep -c '^- name:' scripts/plugin/plugin.yaml)" && \
    for archive in plugins-archive/*.tar.gz; do tar -tzf "$archive" > /dev/null || exit 1; done
RUN go build -tags strictfipsruntime \
    -ldflags "-s -w -X github.com/prometheus/common/version.Version=${PERSES_VERSION} -X github.com/prometheus/common/version.Revision=${PERSES_COMMIT}" \
    -o ./bin/perses ./cmd/perses && \
    go build -tags strictfipsruntime \
    -ldflags "-s -w -X github.com/prometheus/common/version.Version=${PERSES_VERSION} -X github.com/prometheus/common/version.Revision=${PERSES_COMMIT}" \
    -o ./bin/percli ./cmd/percli

FROM registry.access.redhat.com/ubi9-minimal@sha256:d529488be6796da23a6957df54c1ba7319372de0b1e35f941626998ccdbcfa2b
ARG PERSES_VERSION
LABEL konflux.additional-tags=${PERSES_VERSION} \
      org.opencontainers.image.title="Perses with standalone UI" \
      org.opencontainers.image.source="https://github.com/app-sre/container-images" \
      org.opencontainers.image.version=${PERSES_VERSION}
RUN microdnf install -y ca-certificates openssl-libs && microdnf clean all
COPY --from=builder /app/bin/perses /bin/perses
COPY --from=builder /app/bin/percli /bin/percli
COPY --from=builder /app/docs/examples/config.docker.yaml /etc/perses/config.yaml
COPY --from=builder /app/plugins-archive/ /etc/perses/plugins-archive/
COPY --from=builder /app/LICENSE /LICENSE
COPY --from=builder /plugins /etc/perses/plugins
COPY --from=builder /etc/mime.types /etc/mime.types
RUN chown -R 65534:0 /etc/perses && chmod -R g=u /etc/perses && \
    mkdir -p /perses && chgrp -R 0 /perses && chmod -R g=u /perses
WORKDIR /perses
USER 65534:0
EXPOSE 8080
VOLUME ["/perses"]
ENTRYPOINT ["/bin/perses"]
CMD ["--config=/etc/perses/config.yaml", "--log.level=error"]
