FROM registry.access.redhat.com/ubi8/go-toolset:1.26.11-1796906311@sha256:f12d0a45aac54e8f0ded68499767e4fc8d847793d0e67dc3d7ba0380f9849101 as builder
ENV GOPATH=/go/
ENV GO111MODULE=on
USER root
WORKDIR /go/src/github.com/prometheus-community/jiralert
RUN git clone \
    https://github.com/prometheus-community/jiralert.git .
RUN git checkout d43cbab62126d543e8e789f6374d9e745693cce2
# run just build and skip all other steps because the linter needs to much memory
RUN make build

FROM registry.access.redhat.com/ubi8-minimal:8.10-1796806939@sha256:732ff27c1d7fcb9e94a7cc828efaa9c71d4c0345929bf566952a70a309b2aea9
LABEL konflux.additional-tags=1.0.2
RUN microdnf update -y \
    && rm -rf /var/cache/yum \
    && microdnf install ca-certificates
WORKDIR /
COPY --from=builder /go/src/github.com/prometheus-community/jiralert/jiralert /usr/bin
ENTRYPOINT ["/usr/bin/jiralert"]
