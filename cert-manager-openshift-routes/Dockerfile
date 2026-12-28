FROM registry.access.redhat.com/hi/core-runtime:2.43-openssl-fips@sha256:7c38e88afe192f48963e5f4a75fd74846ad7920169d3269fbc3b384c95cfc6c8
LABEL maintainer="cert-manager Authors <cert-manager-dev@googlegroups.com>"

COPY --from=ghcr.io/cert-manager/cert-manager-openshift-routes:v0.12.0@sha256:74d1ac30480ba6a37045124cbcfc439cd8a208a4a15857698bd862c300fc2121 /ko-app/cmd /ko-app/cmd

USER 65532

ENTRYPOINT ["/ko-app/cmd"]
