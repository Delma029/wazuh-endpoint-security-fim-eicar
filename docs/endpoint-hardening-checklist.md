# Endpoint Hardening Checklist

**System:** Ubuntu Server (ubuntu-VirtualBox)
**Context:** Findings and recommendations arising from Project Sentry (SSH brute-force detection) and the accompanying Endpoint Security exercise (FIM + EICAR malware detection).

---

## 1. Least Privilege

- [ ] Audit all accounts with `sudo` access; remove it from any account that doesn't strictly require it.
  ```bash
  getent group sudo
  ```
- [ ] The `testuser` account created for attack simulation should be deleted or disabled now that testing is complete — it should never have standing access on a production-equivalent host.
  ```bash
  sudo userdel -r testuser
  ```
- [ ] Confirm no account has an unnecessarily weak or dictionary-guessable password (the root cause of the successful brute-force in this project).
- [ ] Restrict write access to any FIM-monitored directories to only the accounts that legitimately need it.

## 2. Authentication Hardening

- [ ] Disable SSH password authentication; enforce key-based auth only.
  ```
  # /etc/ssh/sshd_config
  PasswordAuthentication no
  PubkeyAuthentication yes
  ```
- [ ] Configure OS-level account lockout after N failed attempts (identified as a gap in this project — detection and IP-block were confirmed, but OS-level lockout was not).
  ```
  # /etc/security/faillock.conf
  deny = 5
  unlock_time = 600
  ```
- [ ] Consider disabling direct root SSH login (`PermitRootLogin no`).

## 3. Patch Cadence

- [ ] Confirm unattended-upgrades is installed and enabled for security patches.
  ```bash
  sudo apt install unattended-upgrades -y
  sudo dpkg-reconfigure --priority=low unattended-upgrades
  ```
- [ ] Establish and document a regular manual patch review cadence (e.g. weekly) for packages unattended-upgrades doesn't cover automatically (kernel, OpenSSH major versions).
  ```bash
  sudo apt list --upgradable
  ```

## 4. Disable Unused Services

- [ ] Review all enabled services and disable anything not required for this host's role.
  ```bash
  systemctl list-unit-files --state=enabled
  ```
- [ ] Pay particular attention to any listening network services beyond SSH; confirm each is intentional.
  ```bash
  sudo ss -tulnp
  ```

## 5. File Integrity Monitoring Scope

- [ ] Confirm FIM (`syscheck`) is scoped to genuinely sensitive paths (e.g. `/etc`, application config/data directories) rather than the entire filesystem — full-filesystem monitoring creates excessive alert noise and performance overhead without proportional security value.
- [ ] Periodically review the FIM directory list as the system's role evolves, adding new sensitive paths and removing test/temporary ones (e.g. remove `/home/ubuntu/eicar-test` once testing is finalized).

## 6. Antivirus / Endpoint Detection Presence

- [ ] Confirm ClamAV (or an equivalent AV/EDR engine) is not just installed but scheduled to run regularly, not only on-demand.
  ```bash
  sudo systemctl status clamav-freshclam
  crontab -l | grep clamscan
  ```
- [ ] Consider integrating ClamAV's detection log directly into Wazuh (as a `<localfile>` source) so malware detections generate correlated SIEM alerts automatically, rather than relying on manually-run scans.

## 7. Known Findings From This Assessment

- Rootcheck flagged `/bin/diff` and `/usr/bin/diff` as a "Trojaned version of file" (rule 510) — this was investigated and confirmed to be a **known generic false positive** in Wazuh/OSSEC's rootcheck signature set, not an actual compromise. No remediation needed, but worth noting so it isn't re-investigated unnecessarily in future assessments.
- The SSH brute-force attack succeeded against the `testuser` account specifically because its password was deliberately set to a value near the top of a public wordlist for testing purposes. This is not representative of a production account and should not be interpreted as a general password-policy failure on this host — but it does validate that weak passwords remain trivially crackable, reinforcing the need for the authentication hardening measures above.

---

*This checklist was developed from direct findings during hands-on SIEM deployment, attack simulation, and detection testing — not a generic template.*
