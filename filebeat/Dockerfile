FROM docker.elastic.co/beats/filebeat:8.11.0

USER root
COPY filebeat.yml /usr/share/filebeat/filebeat.yml

# Paksa kepemilikan dan izin akses ketat (644)
RUN chown root:filebeat /usr/share/filebeat/filebeat.yml && \
    chmod 644 /usr/share/filebeat/filebeat.yml

# USER filebeat