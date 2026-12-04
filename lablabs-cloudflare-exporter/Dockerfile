FROM registry.access.redhat.com/ubi8/go-toolset:1.26.11-1796321838@sha256:4fd84734f381a47f1dfdd3c349a5a369bc9cc4382d341b20b2f2a1b60af2a68f as builder
ENV GOPATH=/go/
ENV GO111MODULE=on
USER root
WORKDIR /go/src/github.com/app-sre/cloudflare-exporter
RUN git clone \
    -b 0.0.14-fork-lp-metrics \
    https://github.com/app-sre/cloudflare-exporter.git .
# RUN go get -d -v
RUN CGO_ENABLED=0 GOOS=linux go build -o cloudflare_exporter .

FROM registry.access.redhat.com/ubi8-minimal:8.10-1796230907@sha256:fce9262f5667a34fe42c72ccd0489f6b36c4870a19e0a54b90ec25d11e44e36a
RUN microdnf update -y \
    && rm -rf /var/cache/yum \
    && microdnf install ca-certificates
WORKDIR /
COPY --from=builder /go/src/github.com/app-sre/cloudflare-exporter/cloudflare_exporter /usr/bin
ENTRYPOINT ["/usr/bin/cloudflare_exporter"]
