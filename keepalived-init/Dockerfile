FROM registry.access.redhat.com/ubi9-init:latest@sha256:f2fb043d31bc948a9f11f2730ea2fcf399cbf124c283972d7b393fefb204644e

RUN dnf install -y keepalived; dnf clean all; systemctl enable keepalived

ENTRYPOINT ["/sbin/init"]
CMD ["/sbin/init"]
