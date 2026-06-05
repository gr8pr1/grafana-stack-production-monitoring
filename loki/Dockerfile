FROM alpine:3.19 AS tools
FROM grafana/loki:3.6.4
COPY --from=tools /bin/busybox /bin/busybox
