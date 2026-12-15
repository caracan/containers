FROM registry.access.redhat.com/ubi9-init:latest@sha256:59a4e5743ba696e9ddd7a3fbc7bc87b2eb55350266d4a03b8516efe6ceedf95b

RUN dnf install -y keepalived; dnf clean all; systemctl enable keepalived

ENTRYPOINT ["/sbin/init"]
CMD ["/sbin/init"]
