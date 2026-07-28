# Endpoint Security: File Integrity Monitoring & Malware Signature Detection Using Wazuh

> Two independent endpoint detection mechanisms, validated on the same host: File Integrity Monitoring (does a file's *state* change?) and signature-based antivirus (does a file's *content* match something known-malicious?). Neither alone tells the full story — this project proves both, separately, on the same artifact.

**Author:** [Your Name] · **Date:** July 28, 2026 · **Lab Environment:** Ubuntu Server (Wazuh Manager, self-monitored as Agent 000)

## Contents
- [Objective](#objective)
- [Environment](#environment)
- [Methodology](#methodology)
- [Findings](#findings)
- [Endpoint Hardening Recommendations](#endpoint-hardening-recommendations)
- [Conclusion](#conclusion)
- [Evidence Index](#evidence-index)

## Objective

This project demonstrates endpoint-level security detection, distinct from the network-level (firewall/IDS) and SIEM-correlation (SSH brute-force) detection covered in companion projects. The goal was to enable Wazuh's File Integrity Monitoring (FIM) module, validate that it detects real-time file changes in a designated directory, and confirm that a standard malware signature (the EICAR test file) is correctly identified by an antivirus engine — establishing endpoint-level visibility that complements network and SIEM-level detection.

## Environment

| Component | Detail |
|---|---|
| Host | Ubuntu Server (`ubuntu-VirtualBox`) |
| Wazuh version | 4.9.2 (Manager, Indexer, Dashboard — all-in-one install) |
| Monitoring mode | Self-monitoring (Agent 000, local) |
| FIM watched path | `/home/ubuntu/eicar-test` |
| Antivirus engine | ClamAV 1.5.3 |

This project reuses the same Ubuntu host as the SSH brute-force detection project, but the FIM and malware-detection capabilities exercised here operate at the filesystem and endpoint level, independent of that project's authentication-log correlation rules.

## Methodology

**1. Enable File Integrity Monitoring**

The `<syscheck>` block in `/var/ossec/etc/ossec.conf` was configured to monitor a dedicated test directory in real time:
```xml
<syscheck>
  <disabled>no</disabled>
  <frequency>300</frequency>
  <directories check_all="yes" realtime="yes">/home/ubuntu/eicar-test</directories>
  ...
</syscheck>
```
The Wazuh Manager was restarted, and the FIM baseline scan was confirmed to complete successfully via `ossec.log` before any test files were introduced.

![FIM Configuration](screenshots/01-fim-config/syscheck-block.png)

**2. Validate real-time change detection**
```bash
echo "test file" > /home/ubuntu/eicar-test/testfile.txt
```
Wazuh's real-time monitoring (`realtime="yes"`) detected the change without waiting for the next scheduled scan cycle.

![FIM Baseline & Test File Event](screenshots/02-fim-baseline/rule-550-testfile.png)

**3. Introduce the EICAR test file**

The industry-standard EICAR test string — a file universally recognized by antivirus engines as a safe detection-test signature, containing no actual malicious code — was downloaded into the same monitored directory:
```bash
curl -O https://secure.eicar.org/eicar.com.txt
```

**4. Malware signature detection via ClamAV**
```bash
sudo apt install clamav clamav-daemon -y
sudo freshclam
clamscan /home/ubuntu/eicar-test/eicar.com.txt
```

![ClamAV Detection Output](screenshots/03-eicar-detection/clamav-eicar-found.png)
![FIM Event for EICAR File](screenshots/03-eicar-detection/rule-550-eicar.png)

**5. Endpoint hardening review**

A hardening checklist covering least privilege, authentication hardening, patch cadence, unused service reduction, FIM scope discipline, and antivirus presence was compiled as a companion document: [`docs/endpoint-hardening-checklist.md`](docs/endpoint-hardening-checklist.md).

## Findings

### FIM detected the test file change

| Field | Value |
|---|---|
| Rule ID | 550 |
| Rule Description | Integrity checksum changed |
| Rule Level | 7 |
| MITRE ATT&CK | T1565.001 — Stored Data Manipulation (Impact) |
| Path | `/home/ubuntu/eicar-test/testfile.txt` |
| Event Type | `modified` |

The alert included full before/after file metadata (MD5, SHA1, SHA256 hashes; modification time; permissions) — forensically useful detail, not just a bare "file changed" flag.

### ClamAV correctly identified the EICAR signature
```
/home/ubuntu/eicar-test/eicar.com.txt: Eicar-Test-Signature FOUND
Infected files: 1
```
Confirms a functioning, signature-based malware detection capability on the endpoint, independent of Wazuh's own alerting.

### FIM independently detected the EICAR file

| Field | Value |
|---|---|
| Rule ID | 550 |
| Path | `/home/ubuntu/eicar-test/eicar.com.txt` |
| MD5 (after) | `44d88612fea8a8f36de82e1278abb02f` |

This MD5 matches the publicly documented, universally recognized hash of the official EICAR test file — independently confirming the correct file was used and correctly hashed by Wazuh's FIM engine.

### A note on a separate, unrelated false positive

During this exercise, Wazuh's **rootcheck** module (not FIM) flagged `/bin/diff` and `/usr/bin/diff` as a "Trojaned version of file" (rule 510). This was investigated against the raw alert log and confirmed to be a well-documented, generic false-positive pattern in Wazuh/OSSEC's rootcheck signature set — not an actual indicator of compromise. Noted here for completeness and to avoid it being mistaken for FIM or malware-detection evidence; it required no remediation.

### Detection layer distinction

This exercise deliberately separates two mechanisms often conflated:
- **FIM (rule 550)** detects that a file *changed* — no concept of whether the change is malicious, purely integrity-based.
- **ClamAV** detects that a file's *content* matches a known signature — no concept of file integrity history.

Both fired independently and correctly for the same file, demonstrating that layered endpoint detection (integrity + signature-based) provides broader coverage than either alone: FIM would not have flagged the file as *malicious* on its own, and a standalone antivirus scan run outside of FIM would not have produced a forensic change record with hashes and timestamps.

## Endpoint Hardening Recommendations

Full checklist in [`docs/endpoint-hardening-checklist.md`](docs/endpoint-hardening-checklist.md). Key highlights arising directly from this exercise:

1. Delete or disable any test accounts created during evaluation (e.g. `testuser` from the companion SSH project) — standing test accounts should never persist past the testing window.
2. Scope FIM to genuinely sensitive paths rather than the full filesystem, to avoid alert noise and performance overhead.
3. Move ClamAV from on-demand scanning to a scheduled or on-access model, and consider feeding its logs into Wazuh for correlated alerting rather than relying on manual scans.
4. Treat the rootcheck false positive above as documented and closed, rather than re-investigating it in future assessments.

## Conclusion

This project validated two independent, complementary endpoint detection mechanisms on a Wazuh-monitored Linux host: File Integrity Monitoring, which correctly identified both a benign test file change and the introduction of the EICAR file at the filesystem level; and ClamAV, which correctly identified the EICAR file's content as a known signature at the malware-detection level. The project also surfaced and correctly triaged a genuine false positive (a rootcheck "trojaned binary" alert), demonstrating the practical analyst skill of distinguishing real findings from noise. A significant portion of the effort went into diagnosing and resolving configuration and version-management issues — a realistic reflection of the operational overhead involved in maintaining a SIEM deployment, not just using one once it's already running.

## Evidence Index

| Folder | Contents |
|---|---|
| `screenshots/01-fim-config/` | `syscheck` configuration block |
| `screenshots/02-fim-baseline/` | FIM baseline scan completion, test file change event (rule 550) |
| `screenshots/03-eicar-detection/` | EICAR download, ClamAV detection output, FIM event for the EICAR file (rule 550) |
| `docs/endpoint-hardening-checklist.md` | Hardening recommendations and documented findings |
