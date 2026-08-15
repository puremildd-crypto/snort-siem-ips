FROM ubuntu:22.04

# Hindari prompt interaktif
ENV DEBIAN_FRONTEND=noninteractive

# Update dan install dengan izin root penuh
RUN apt-get update && apt-get install -y openssh-server sudo && \
    mkdir -p /var/run/sshd && \
    chmod 0755 /var/run/sshd

# Set password root untuk simulasi serangan
RUN echo 'root:password123' | chpasswd

# Izinkan login root
RUN sed -i 's/#PermitRootLogin prohibit-password/PermitRootLogin yes/' /etc/ssh/sshd_config

EXPOSE 22
CMD ["/usr/sbin/sshd", "-D"]