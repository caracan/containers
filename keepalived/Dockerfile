FROM registry.access.redhat.com/ubi9:latest@sha256:737372cd5a3c4df27e642c932737787c1374241ba616b1dea5277e1a8264f252 

RUN dnf install -y keepalived; dnf clean all

ENTRYPOINT ["/usr/sbin/keepalived","-f", "/etc/keepalived/keepalived.conf", "-l", "-n"]
