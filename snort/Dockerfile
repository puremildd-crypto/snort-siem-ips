FROM ubuntu:22.04

# Non-interaktif agar tidak berhenti minta input
ENV DEBIAN_FRONTEND=noninteractive

# Update dan install paket dasar yang dibutuhkan
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    snort \
    libpcap-dev \
    libnetfilter-queue-dev \
    iptables \
    iproute2 \
    tcpdump \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

# Buat folder yang dibutuhkan
RUN mkdir -p /etc/snort/rules /var/log/snort /var/log/shared/snort

WORKDIR /etc/snort
CMD ["sleep", "infinity"]