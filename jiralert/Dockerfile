FROM registry.access.redhat.com/ubi8/go-toolset:1.27.5-1797532185@sha256:94c0579a1240b54db43feddf7013938d8b359cc0d2ba94e87301cfe6f424adad as builder
ENV GOPATH=/go/
ENV GO111MODULE=on
USER root
WORKDIR /go/src/github.com/prometheus-community/jiralert
RUN git clone \
    https://github.com/prometheus-community/jiralert.git .
RUN git checkout d43cbab62126d543e8e789f6374d9e745693cce2
# run just build and skip all other steps because the linter needs to much memory
RUN make build

FROM registry.access.redhat.com/ubi8-minimal:8.10-1797496006@sha256:5034109dae7dc4e823d73f62de5ee8ee93642c8c5285a93a107e4338d52571ff
LABEL konflux.additional-tags=1.0.2
RUN microdnf update -y \
    && rm -rf /var/cache/yum \
    && microdnf install ca-certificates
WORKDIR /
COPY --from=builder /go/src/github.com/prometheus-community/jiralert/jiralert /usr/bin
ENTRYPOINT ["/usr/bin/jiralert"]
