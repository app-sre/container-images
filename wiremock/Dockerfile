# Rebuild to refresh signatures and attestations for Conforma (#338).
FROM registry.access.redhat.com/ubi9/openjdk-21-runtime:1.24-6@sha256:1b6aaa0c6a87d0edf75abdb4f57f52d49b3cd2a82bc23578323bec3c51aac1fe

COPY LICENSE /licenses/LICENSE

ENV WIREMOCK_VERSION=3.3.1

WORKDIR /deployments

ADD --chmod=644 --chown=$USER:0 https://repo1.maven.org/maven2/org/wiremock/wiremock-standalone/$WIREMOCK_VERSION/wiremock-standalone-$WIREMOCK_VERSION.jar /deployments/wiremock-standalone.jar

VOLUME /deployments/mappings

VOLUME /deployments/__files

EXPOSE 8080
