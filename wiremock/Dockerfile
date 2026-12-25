# Rebuild to refresh signatures and attestations for Conforma (#338).
FROM registry.access.redhat.com/ubi9/openjdk-21-runtime:1.24-17@sha256:b93ab85bbb317a3de389884ab84066b888a3fd9e447a24480281668704fdf21b

COPY LICENSE /licenses/LICENSE

ENV WIREMOCK_VERSION=3.3.1

WORKDIR /deployments

ADD --chmod=644 --chown=$USER:0 https://repo1.maven.org/maven2/org/wiremock/wiremock-standalone/$WIREMOCK_VERSION/wiremock-standalone-$WIREMOCK_VERSION.jar /deployments/wiremock-standalone.jar

VOLUME /deployments/mappings

VOLUME /deployments/__files

EXPOSE 8080
