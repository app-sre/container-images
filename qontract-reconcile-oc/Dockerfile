FROM registry.access.redhat.com/ubi9/ubi:9.9-1796882340@sha256:b53a088876cc7b894a4facb45f9e9833bd13f33c017208932ad24d263314c7b9
LABEL konflux.additional-tags=1.0.3

WORKDIR /work

ENV OC_VERSIONS="4.10.15 4.12.46 4.16.2"

RUN for version in ${OC_VERSIONS}; do \
    mkdir ${version}; \
    curl -sfL https://mirror.openshift.com/pub/openshift-v4/clients/ocp/${version}/openshift-client-linux.tar.gz \
    -o ./${version}/oc.tar.gz && \
    tar -zvxf ./${version}/oc.tar.gz -C ./${version} && \
    rm ./${version}/oc.tar.gz && \
    rm ./${version}/README.md; \
    done
