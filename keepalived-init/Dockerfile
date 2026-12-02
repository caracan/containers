FROM registry.access.redhat.com/ubi9-init:latest@sha256:574c248bff94a0e3a13e249cf96118f80b647ac9faebf239faad392895787f7d

RUN dnf install -y keepalived; dnf clean all; systemctl enable keepalived

ENTRYPOINT ["/sbin/init"]
CMD ["/sbin/init"]
