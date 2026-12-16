FROM registry.access.redhat.com/ubi9:latest@sha256:5a8ffcd8a905eca361a27b1e0fb0ce3d0bd764ae07e62f2c1e8e0dba5932339a 

RUN dnf install -y keepalived; dnf clean all

ENTRYPOINT ["/usr/sbin/keepalived","-f", "/etc/keepalived/keepalived.conf", "-l", "-n"]
