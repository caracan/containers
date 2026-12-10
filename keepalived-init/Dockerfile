FROM registry.access.redhat.com/ubi9-init:latest@sha256:98707cb82949030d3bfde27feda5fc92e35d2d184a65ad8ddbac11417f84abfa

RUN dnf install -y keepalived; dnf clean all; systemctl enable keepalived

ENTRYPOINT ["/sbin/init"]
CMD ["/sbin/init"]
