# SSH Brute-Force Detection Dashboard (Splunk + Docker)

A containerized home lab that detects SSH brute-force attacks against a Linux server using Splunk, built with Docker on WSL2.

## Overview

Brute-forcing is still one of the simplest ways attackers try to compromise a user account. It no longer requires someone to sit and guess passwords by hand, freely available tools like Hydra will do it for them, even though the people who build these tools don't intend them for malicious use. Because of this, security teams need to stay vigilant and be able to recognize abnormally high volumes of failed login activity. This lab demonstrates exactly that: a Splunk SIEM hosted on Docker, a target server with an intentionally weak user password, and an attacker host running Kali Linux and Hydra. By simulating how easily this kind of attack can be carried out, the lab is meant to help analysts recognize the pattern.

## Architecture

- **Three Docker containers**:
  - Victim "target" is an Ubuntu  container running an OpenSSH server and rsyslog, with one account (labuser) set to an intentionally weak password (password123).&#32;
  - &#32;"attacker" is a Kali Linux (rolling) container with Hydra and an SSH client pre-installed.&#32;
  - a Splunk Enterprise container that reads the target's logs and does the actual detection.
- **How the log data travels:** `target` writes its SSH authentication events into a Docker-managed shared volume. `splunk` mounts that same volume read-only. the two containers only ever meet through this one shared drop-box, which keeps the setup simple and the containers decoupled.
- **Network isolation:** `target` and `attacker` sit together on a Docker network marked `internal: true` . there is no internet access, and no route back to the host machine. I tried recreating the "host-only network" requirement from the original VirtualBox version of this lab, but with docker instead. `splunk` sits on a separate, normal network so its web UI stays reachable from the host browser.&#32;

## Tools used

Docker, Docker Compose, WSL2, Splunk Enterprise, Hydra, Kali Linux, Ubuntu Server 24.04, OpenSSH, rsyslog, PowerShell.

## How to run it

1. Install Docker Desktop with the WSL2 backend enabled.
2. Clone the repo:

   ```
   git clone https://github.com/myshkash/ssh-bruteforce-detection-lab.git
   cd ssh-bruteforce-detection-lab
   ```
3. Copy `.env.example` to `.env` and set your own `SPLUNK_PASSWORD`.
4. Build and start everything:

   ```
   docker compose up -d --build
   ```
5. Open `http://localhost:8000` and log in as `admin` with the password from your `.env`.
6. In Splunk: **Settings > Add Data > Monitor > Files & Directories**, browse to `/var/log/target/auth.log`, set the source type to `linux_secure`, and create a new index called `ssh_lab`.
7. Run the attack (see below), then search `index=ssh_lab` in Splunk to confirm the data is flowing.

## Attack simulation

From the attacker container, Hydra runs a dictionary attack against the target's SSH service:

```
hydra -l labuser -P /tmp/short.txt -t 4 ssh://target
```

Instead of the full 14 million line wordlist called rockyou.txt, a shortened 300 line slice was used (with the real password added at the end). This was faster for Hydra to work through and didn't need anywhere near the processing time a full real brute-force attempt would take, while still producing the exact same attack pattern for Splunk to detect.

Hydra successfully found the correct password (password123 for labuser), confirming the account was compromised.

## Detect it on Splunk (SPL searches)

**Failed logins over time:**

```
index=ssh_lab sourcetype=linux_secure "Failed password"
| rex "from (?<src_ip>\d+\.\d+\.\d+\.\d+)"
| timechart span=1m count by src_ip
```

This records failed login attempts in 1 minute buckets, counted by source IP, and is what shows the spike in the dashboard. Depending on how many times the target container was rebuilt during setup (Docker assigns a new internal IP each rebuild), this search may show the burst attributed to one or two different IPs rather than just one.

**Top attacking IPs:**

```
index=ssh_lab sourcetype=linux_secure "Failed password"
| rex "from (?<src_ip>\d+\.\d+\.\d+\.\d+)"
| stats count by src_ip
| sort -count
```

This ranks source IPs by total failed login count, making the attacker obvious at a glance.

**Targeted usernames:**

```
index=ssh_lab "Failed password"
| rex "for (invalid user )?(?<user>\S+) from"
| stats count by user
| sort -count
```

This shows which accounts were targeted, in this lab, just labuser.

Alongside the failed attempts, searching for "accepted password" surfaces a single successful login event which is the indicator that the attacker ultimately got in.

## Results

<img width="1668" height="1320" alt="SSH Brute-Force Detection" src="https://github.com/user-attachments/assets/000804bf-a26a-46b8-867c-314c0c319bfa" />
(CHECK  SSH Brute-Force Detection.png in files)

The spike proves the sheer number of times the account was hit by someone who clearly didn't know the password on the first (or hundredth) try. The attacking IP was `172.20.0.2`.

## MITRE ATT&CK mapping

This lab maps to **T1110.001 – Brute Force: Password Guessing**, where an attacker sends repeated login attempts against a target account over SSH, LDAP, a web/API login form, or similar until a valid password is found.

## Recommendations for real production environments

- Enforce a strong password policy, and be proactive about rotating credentials if notified of a password leak.
- Enable MFA across the environment, not just on individual accounts.
- Deploy an account lockout or login timeout policy that kicks in after a defined number of failed attempts.

## What went wrong for me&#32;

- **Splunk wasn't extracting the `src_ip` field automatically.** The raw log line didn't match Splunk's built-in field extractions for this sourcetype, so the field had to be defined manually with a regular expression pattern (`rex "from (?<src_ip>\d+\.\d+\.\d+\.\d+)"`) in each search before the IP could be used in the SPL searches.
- **rsyslog silently failed to write the log file at all.** The shared log folder was owned by `root` with default permissions, but rsyslog runs as the low-privilege `syslog` user so it had no permission to create the file, and kept retrying and failing in a loop. This was fixed by changing the folder's ownership to `syslog:adm` and making it group-writable in the target container's Dockerfile.

## Disclaimer

This lab was performed in a containerized, isolated lab environment with intentionally weak credentials, for educational purposes only.
