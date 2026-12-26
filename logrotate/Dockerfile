FROM registry.access.redhat.com/ubi9/ubi-minimal:9.9-1798010985@sha256:66d1fdeeb28ccb47a769750494fddba2b23ddbca7dc3958f67ede3ff1d501b3d
LABEL konflux.additional-tags=1.0.4

# Install logrotate
RUN microdnf update -y && \
    microdnf install -y logrotate && \
    microdnf clean all

RUN mkdir -p /etc/logrotate.d

# Default command to run logrotate
# Meant to be overridden by the user
CMD ["logrotate", "/etc/logrotate.d/log_to_rotate"]
