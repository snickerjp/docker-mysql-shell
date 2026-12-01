FROM debian:13-slim@sha256:8aa5a7bf5a1955bddbe7d74fcdd0b91ab30e74362a8b73af672b0481b35b44a0

ARG DEBIAN_FRONTEND=noninteractive
ARG MYSQL_SHELL_VERSION=26.10.0
ARG DEBIAN_VERSION=debian13

# Create a user for the container
RUN useradd -ms /bin/bash mysqlshelluser

RUN apt-get update && apt-get install -y \
    wget \
    && rm -rf /var/lib/apt/lists/* \
    && wget https://dev.mysql.com/get/Downloads/MySQL-Shell/mysql-shell_${MYSQL_SHELL_VERSION}-1${DEBIAN_VERSION}_amd64.deb \
    && apt-get update \
    && apt-get install -y ./mysql-shell_${MYSQL_SHELL_VERSION}-1${DEBIAN_VERSION}_amd64.deb \
    && rm -f mysql-shell_${MYSQL_SHELL_VERSION}-1${DEBIAN_VERSION}_amd64.deb \
    && apt-get remove -y wget \
    && apt-get autoremove -y \
    && rm -rf /var/lib/apt/lists/*

# Switch to the non-root user
USER mysqlshelluser

# Add a healthcheck
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 CMD mysqlsh --version || exit 1

ENTRYPOINT ["mysqlsh"]
CMD ["--version"]
