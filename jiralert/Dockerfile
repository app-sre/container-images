FROM registry.access.redhat.com/ubi8/go-toolset:1.27.5-1798099774@sha256:6aa38a30d0ef7e4f1fb219c32d6ac84e01a9314c7be205248f93b4c4cab576bf as builder
ENV GOPATH=/go/
ENV GO111MODULE=on
USER root
WORKDIR /go/src/github.com/prometheus-community/jiralert
RUN git clone \
    https://github.com/prometheus-community/jiralert.git .
RUN git checkout d43cbab62126d543e8e789f6374d9e745693cce2
# run just build and skip all other steps because the linter needs to much memory
RUN make build

FROM registry.access.redhat.com/ubi8-minimal:8.10-1798008477@sha256:3adf3f3aa98223b24cb6ace8095c592d8dd1c6fccb3032727935c8528317df4d
LABEL konflux.additional-tags=1.0.2
RUN microdnf update -y \
    && rm -rf /var/cache/yum \
    && microdnf install ca-certificates
WORKDIR /
COPY --from=builder /go/src/github.com/prometheus-community/jiralert/jiralert /usr/bin
ENTRYPOINT ["/usr/bin/jiralert"]
