FROM registry.access.redhat.com/ubi9:latest@sha256:d23de56b875028e6e557a45a635792feecae22f74fe7794dba41198cae0cc16b 

RUN dnf install -y keepalived; dnf clean all

ENTRYPOINT ["/usr/sbin/keepalived","-f", "/etc/keepalived/keepalived.conf", "-l", "-n"]
