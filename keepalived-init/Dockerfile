FROM registry.access.redhat.com/ubi9-init:latest@sha256:ae6bef2242aaa0fa55d15e786b56cd75d996d0f0f7338f8efdc91f848816ecc6

RUN dnf install -y keepalived; dnf clean all; systemctl enable keepalived

ENTRYPOINT ["/sbin/init"]
CMD ["/sbin/init"]
