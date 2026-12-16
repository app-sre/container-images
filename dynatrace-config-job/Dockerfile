FROM registry.access.redhat.com/ubi9-minimal@sha256:1d62b1883cb801db5602de69e125bc565651709dd454556f13a722b731445820

# https://konflux.pages.redhat.com/docs/users/how-tos/configuring/custom-tags.html
# Set your image version here
LABEL konflux.additional-tags="2.13"

COPY LICENSE /licenses/LICENSE

RUN microdnf install jq-1.6 -y &&\
    microdnf clean all 

USER ${USER}

