FROM registry.access.redhat.com/ubi9:latest@sha256:22e90e7a665159eb25f5a58fd77d44422561a7978e737429d7ba979e14b00450 

RUN dnf install -y keepalived; dnf clean all

ENTRYPOINT ["/usr/sbin/keepalived","-f", "/etc/keepalived/keepalived.conf", "-l", "-n"]
