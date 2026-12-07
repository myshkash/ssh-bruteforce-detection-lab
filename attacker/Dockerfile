FROM kalilinux/kali-rolling
RUN apt-get update && apt-get install -y hydra wordlists openssh-client iputils-ping \
    && gunzip -f /usr/share/wordlists/rockyou.txt.gz \
    && rm -rf /var/lib/apt/lists/*
CMD ["sleep", "infinity"]