FROM registry.access.redhat.com/ubi9-init:latest@sha256:34cb8f9e0e0e03b52f9653cbc692db177d7097173a6fa6db23983fbee279eee1

RUN dnf install -y keepalived; dnf clean all; systemctl enable keepalived

ENTRYPOINT ["/sbin/init"]
CMD ["/sbin/init"]
