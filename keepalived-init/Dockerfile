FROM registry.access.redhat.com/ubi9-init:latest@sha256:369b1cbb5a2aa6915d1378db9a27cf57a4899287feff21e0e2ea5a928c6fe802

RUN dnf install -y keepalived; dnf clean all; systemctl enable keepalived

ENTRYPOINT ["/sbin/init"]
CMD ["/sbin/init"]
