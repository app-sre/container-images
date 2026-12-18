FROM registry.access.redhat.com/ubi9/ubi:9.9-1797496107@sha256:35c93b76060e80aa3c44d2581b35e8d8bc1273e49af5fcb26de3ddf0c8d2c61c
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
