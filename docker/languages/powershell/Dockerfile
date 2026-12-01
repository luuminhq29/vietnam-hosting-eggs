# Vietnam Hosting Universal Docker Image — PowerShell 7.7 (Multi-Arch Debian 13)
# Target Registry (publish required): ghcr.io/luuminhq29/yolks
# Unprivileged runtime compatible with Pterodactyl Wings (/home/container)
FROM debian:13-slim

LABEL org.opencontainers.image.vendor="Vietnam Hosting" \
      org.opencontainers.image.url="https://vietnam-hosting.net" \
      org.opencontainers.image.title="Vietnam Hosting — PowerShell 7.7 (Multi-Arch Debian 13)" \
      org.opencontainers.image.licenses="MIT"

USER root

ENV DEBIAN_FRONTEND=noninteractive \
    LANG=C.UTF-8 \
    LC_ALL=C.UTF-8

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        ca-certificates curl wget git tini procps iproute2 dnsutils unzip zip tar nano vim libicu-dev libssl-dev zlib1g \
    && rm -rf /var/lib/apt/lists/*

RUN ARCH=$(uname -m) && PS_ARCH="x64" && [ "$ARCH" = "aarch64" ] && PS_ARCH="arm64" ; mkdir -p /opt/microsoft/powershell/7 && curl -fsSL "https://github.com/PowerShell/PowerShell/releases/download/v7.7.0/powershell-7.7.0-linux-${PS_ARCH}.tar.gz" -o /tmp/powershell.tar.gz && tar -xzf /tmp/powershell.tar.gz -C /opt/microsoft/powershell/7 && chmod +x /opt/microsoft/powershell/7/pwsh && ln -sf /opt/microsoft/powershell/7/pwsh /usr/local/bin/pwsh && rm -f /tmp/powershell.tar.gz

RUN (id -u container >/dev/null 2>&1 || useradd -m -d /home/container -s /bin/bash container) \
    && mkdir -p /opt/vnh /home/container \
    && chown -R container:container /home/container

COPY core/environment.sh core/startup.sh core/entrypoint.sh core/healthcheck.sh core/nat-ssh.sh core/vps-shell.sh core/proc-limits.sh /opt/vnh/
RUN chmod 755 /opt/vnh/*.sh && echo '/opt/vnh/vps-shell.sh' >> /etc/shells

ENV USER=container HOME=/home/container VNH_CORE_DIR=/opt/vnh \
    POWERSHELL_TELEMETRY_OPTOUT="1"

USER container
WORKDIR /home/container
STOPSIGNAL SIGTERM
ENTRYPOINT ["/usr/bin/tini", "--", "/bin/bash", "/opt/vnh/entrypoint.sh"]
