FROM mcr.microsoft.com/devcontainers/rust:2-1-trixie@sha256:b7d424781c0e8b5b2897f0c57cb69a15675cc2bbd260be24dce6e0672914830e

RUN echo "deb https://deb.debian.org/debian trixie-backports main" > /etc/apt/sources.list.d/trixie-backports.list \
    && apt-get update -o APT::Update::Error-Mode=any \
    && DEBIAN_FRONTEND=noninteractive apt-get dist-upgrade -y \
    && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends -t trixie-backports \
        curl \
        libcurl3t64-gnutls \
        libcurl4-openssl-dev \
        libcurl4t64 \
    && check_min_version() { \
        if [ "$(dpkg-query -W -f='${db:Status-Status}' "$1" 2>/dev/null)" != "installed" ]; then \
            echo "$1 is not installed" >&2; \
            exit 1; \
        fi; \
        installed_version="$(dpkg-query -W -f='${Version}' "$1")"; \
        dpkg --compare-versions "${installed_version}" ge "$2" \
            || { echo "$1 ${installed_version} is older than required version $2" >&2; exit 1; }; \
    }; \
    check_min_version libc6 2.41-12+deb13u6 \
    && check_min_version mercurial 7.0.1-2+deb13u2 \
    && check_min_version imagemagick 8:7.1.1.43+dfsg1-1+deb13u15 \
    && check_min_version libzstd1 1.5.7+dfsg-1+deb13u1 \
    && check_min_version libkrb5-3 1.21.3-5+deb13u2 \
    && check_min_version curl 8.23.0 \
    && check_min_version libcurl4-gnutls 8.23.0 \
    && check_min_version libcurl4-openssl-dev 8.23.0 \
    && check_min_version libcurl4t64 8.23.0 \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*
