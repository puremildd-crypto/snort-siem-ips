FROM ubuntu:latest

# Instal tools serangan
RUN apt-get update && apt-get install -y hydra iputils-ping nmap hping3

# Buat direktori untuk wordlist
RUN mkdir -p /root/wordlists

WORKDIR /root
CMD ["sleep", "infinity"]