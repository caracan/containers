FROM registry.access.redhat.com/ubi9-init:latest@sha256:a70de0e7d0b0de57760d48e203d6ac0c2ed7d623ade2db6f4fc55d33429986f4

RUN dnf install -y keepalived; dnf clean all; systemctl enable keepalived

ENTRYPOINT ["/sbin/init"]
CMD ["/sbin/init"]
