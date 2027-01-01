FROM --platform=$BUILDPLATFORM golang:1.27.5-alpine@sha256:8a75a689dd0c842764e6df05ff6d8a06fd2c2824f3668352f747bef28e6b39fa AS builder
ARG TARGETOS TARGETARCH TARGETVARIANT
WORKDIR /src
COPY datepatcher.go .
RUN if [ "$TARGETARCH" = arm ]; then export GOARM="${TARGETVARIANT#v}"; fi; \
    CGO_ENABLED=0 GOOS="$TARGETOS" GOARCH="$TARGETARCH" go build -trimpath -o /datepatcher datepatcher.go

FROM alpine:3.25.1@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e
ENV LANG=C.UTF-8 TZ=Asia/Shanghai
RUN apk add --no-cache liblognorm tzdata
COPY --from=builder /datepatcher /bin/datepatcher
