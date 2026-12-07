FROM ubuntu:24.04
RUN apt-get update && apt-get install -y openssh-server rsyslog \
    && rm -rf /var/lib/apt/lists/*
RUN mkdir -p /run/sshd /var/log/shared && ssh-keygen -A \
    && useradd -m -s /bin/bash labuser \
    && echo 'labuser:password123' | chpasswd \
    && echo 'PasswordAuthentication yes' >> /etc/ssh/sshd_config
RUN sed -i '/imklog/s/^/#/' /etc/rsyslog.conf
RUN chown syslog:adm /var/log/shared && chmod 775 /var/log/shared
COPY rsyslog-auth.conf /etc/rsyslog.d/10-auth.conf
CMD ["bash", "-c", "rsyslogd; sleep 1; exec /usr/sbin/sshd -D"]