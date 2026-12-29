# Base image updated by Renovate, update versionCompatibility on Alpine base bump
ARG BUILD_FROM=ghcr.io/home-assistant/base:3.24-2026.12.0@sha256:79952bf1e1155b2b2480898792a3168a133bc4c094ed5c0bf343fc2a0d06f858
FROM $BUILD_FROM

# Add env
ENV LANG=C.UTF-8

# Setup base
RUN \
    apk upgrade --no-cache \
    && apk add --no-cache samba wsdd \
    && mkdir -p /var/lib/samba \
    && touch \
        /etc/samba/lmhosts \
        /var/lib/samba/account_policy.tdb \
        /var/lib/samba/registry.tdb \
        /var/lib/samba/winbindd_idmap.tdb

# Copy data
COPY rootfs /

HEALTHCHECK --start-period=3s \
    CMD smbclient -L '\\localhost' -U '%' -m SMB3

ENV \
    LOG_FORMAT="{LEVEL}: {MESSAGE}" \
    S6_STAGE2_HOOK=/etc/s6-overlay/scripts/enable-check.sh

LABEL \
    org.opencontainers.image.title="Home Assistant App: Samba share" \
    org.opencontainers.image.description="Expose Home Assistant folders with SMB/CIFS" \
    org.opencontainers.image.source="https://github.com/home-assistant/app-samba" \
    org.opencontainers.image.licenses="Apache License 2.0"
