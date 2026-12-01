FROM registry.access.redhat.com/ubi9:latest@sha256:3fe9cb1e41ae96bc810fd250c173acc5ec8e4fca154f9888c8d5f33b37d80bb4 

RUN dnf install -y keepalived; dnf clean all

ENTRYPOINT ["/usr/sbin/keepalived","-f", "/etc/keepalived/keepalived.conf", "-l", "-n"]
