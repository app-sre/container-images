FROM registry.access.redhat.com/ubi9-minimal@sha256:cdad2bb34938366adda32bf0577b401825b78c0f07bcf2bbd3242b684320a5eb

# https://konflux.pages.redhat.com/docs/users/how-tos/configuring/custom-tags.html
# Set your image version here
LABEL konflux.additional-tags="2.13"

COPY LICENSE /licenses/LICENSE

RUN microdnf install jq-1.6 -y &&\
    microdnf clean all 

USER ${USER}

