FROM registry.access.redhat.com/ubi9-init:latest@sha256:49a6c69b18986b47860cbc53773ef8513088239f023b2fafa9a9f768364ca790

RUN dnf install -y keepalived; dnf clean all; systemctl enable keepalived

ENTRYPOINT ["/sbin/init"]
CMD ["/sbin/init"]
