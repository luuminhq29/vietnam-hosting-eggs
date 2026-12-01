# Vietnam Hosting Universal Docker Image — SearXNG Privacy Metasearch (2026.11.30)
# Target Registry (publish required): ghcr.io/luuminhq29/yolks
# Unprivileged runtime compatible with Pterodactyl Wings (/home/container)
FROM python:3.13-slim-trixie

LABEL org.opencontainers.image.vendor="Vietnam Hosting" \
      org.opencontainers.image.url="https://vietnam-hosting.net" \
      org.opencontainers.image.title="Vietnam Hosting — SearXNG Privacy Metasearch (2026.11.30)" \
      org.opencontainers.image.licenses="MIT"

USER root

ENV DEBIAN_FRONTEND=noninteractive \
    LANG=C.UTF-8 \
    LC_ALL=C.UTF-8

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        ca-certificates curl wget git tini procps iproute2 dnsutils unzip zip tar nano vim build-essential libffi-dev libssl-dev libxml2-dev libxslt1-dev zlib1g-dev \
    && rm -rf /var/lib/apt/lists/*

RUN mkdir -p /usr/local/searxng && curl -fsSL https://github.com/searxng/searxng/archive/ac80ddb032691c723bdf0ecb4ab71848036a6cb7.tar.gz -o /tmp/searxng.tar.gz && tar -xzf /tmp/searxng.tar.gz --strip-components=1 -C /usr/local/searxng && rm -f /tmp/searxng.tar.gz && pip install --no-cache-dir -r /usr/local/searxng/requirements.txt -r /usr/local/searxng/requirements-server.txt && chmod -R a+rX /usr/local/searxng

RUN (id -u container >/dev/null 2>&1 || useradd -m -d /home/container -s /bin/bash container) \
    && mkdir -p /opt/vnh /home/container \
    && chown -R container:container /home/container

COPY core/environment.sh core/startup.sh core/entrypoint.sh core/healthcheck.sh core/nat-ssh.sh core/vps-shell.sh core/proc-limits.sh /opt/vnh/
RUN chmod 755 /opt/vnh/*.sh && echo '/opt/vnh/vps-shell.sh' >> /etc/shells

ENV USER=container HOME=/home/container VNH_CORE_DIR=/opt/vnh \
    PYTHONPATH="/usr/local/searxng" \
    PYTHONUNBUFFERED="1"

USER container
WORKDIR /home/container
STOPSIGNAL SIGTERM
ENTRYPOINT ["/usr/bin/tini", "--", "/bin/bash", "/opt/vnh/entrypoint.sh"]
