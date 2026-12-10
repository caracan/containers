FROM registry.access.redhat.com/ubi9-init:latest@sha256:cff2332cfd12f329ba436e9a9fcd88fbb64d3dea2ab8d862422fae58cfc99ffd

RUN dnf install -y keepalived; dnf clean all; systemctl enable keepalived

ENTRYPOINT ["/sbin/init"]
CMD ["/sbin/init"]
