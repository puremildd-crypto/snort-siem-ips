# Intrusion Prevention System (IPS) & SIEM dengan Snort, ELK Stack, dan Filebeat

Proyek ini mengimplementasikan sistem pencegahan intrusi (**Intrusion Prevention System - IPS**) berbasis **Snort** yang terintegrasi dengan **SIEM (Security Information and Event Management)** menggunakan **Elasticsearch, Logstash, Kibana (ELK Stack)**, dan **Filebeat**.

Sistem ini dikonfigurasi dalam mode **Inline (IPS)** menggunakan `iptables` dan `NFQUEUE` untuk mendeteksi dan secara otomatis memblokir (drop) lalu lintas berbahaya sebelum mencapai server target.

---

## 🏗️ Arsitektur & Komponen

Proyek ini dibangun di atas Docker Compose dan terdiri dari beberapa layanan berikut:

1. **`victim_ssh`**: Kontainer target (korban) yang menjalankan layanan SSH server (`sshd`).
2. **`attacker` & `attacker2`**: Kontainer penyerang yang digunakan untuk mensimulasikan berbagai serangan keamanan.
3. **`snort`**: Kontainer Snort IPS yang menyaring lalu lintas jaringan ke `victim_ssh` menggunakan antrean netfilter (`NFQUEUE`).
4. **`filebeat`**: Mengumpulkan log alert dari Snort (`/var/log/snort/alert`) secara real-time dan meneruskannya ke Logstash.
5. **`logstash`**: Menerima log dari Filebeat, melakukan parsing, mengelompokkan jenis serangan, dan mengirimkannya ke Elasticsearch.
6. **`elasticsearch`**: Menyimpan log dan alert serangan secara terpusat.
7. **`kibana`**: Menyediakan dasbor visualisasi untuk memantau alert serangan secara real-time.

---

## 🔒 Aturan Deteksi Snort (`local.rules`)

Snort dikonfigurasi untuk mendeteksi dan menjatuhkan (**drop**) paket untuk serangan berikut:

* **SSH Brute Force**: Memblokir IP penyerang jika melakukan percobaan koneksi SSH lebih dari 5 kali dalam 60 detik.
* **ICMP Ping Sweep**: Memblokir upaya pemindaian host aktif menggunakan ping (ICMP Echo Request).
* **TCP Port Scan**: Memblokir upaya pemindaian port terbuka (SYN scan) jika terdeteksi lebih dari 20 koneksi dalam 10 detik.
* **TCP SYN Flood**: Memblokir serangan penolakan layanan (DoS) berupa pembanjiran paket SYN (lebih dari 100 paket dalam 10 detik).

---

## 🚀 Cara Menjalankan Proyek

### 1. Prasyarat
Pastikan Anda sudah menginstal:
* [Docker](https://docs.docker.com/get-docker/)
* [Docker Compose](https://docs.docker.com/compose/install/)

### 2. Memulai Layanan
Jalankan perintah berikut pada direktori utama proyek untuk membangun image dan memulai semua kontainer:

```bash
docker-compose up -d --build
```

### 3. Memantau Log & Alert
* **Kibana UI**: Akses dashboard Kibana melalui browser di `http://localhost:5601`.
* **Logstash Output**: Cek pemrosesan log secara langsung menggunakan perintah:
  ```bash
  docker logs -f logstash
  ```
* **Snort Logs**: Untuk melihat log deteksi mentah dari Snort:
  ```bash
  docker exec -it snort cat /var/log/snort/alert
  ```

---

## 📂 Struktur Direktori

```text
├── attacker/            # Konfigurasi kontainer penyerang & wordlist
├── victim/              # Konfigurasi kontainer korban (SSH server)
├── snort/               # Konfigurasi Snort (snort.conf, local.rules)
├── filebeat/            # Konfigurasi pengiriman log alert
├── logstash/            # Pipeline penyaringan & pengiriman log ke Elasticsearch
├── docker-compose.yml   # Orkestrasi seluruh container stack
└── README.md            # Dokumentasi proyek
```
