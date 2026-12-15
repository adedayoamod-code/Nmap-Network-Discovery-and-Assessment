# Nmap Network Discovery and Assessment

A practical portfolio project documenting authorised network discovery and TCP service enumeration with Nmap 7.98 on Kali Linux.

## Scope and authorisation

- Scanner: Kali Linux, Nmap 7.98
- Scanner address: 172.20.10.4/28 (`eth0`)
- Discovery subnet: 172.20.10.0/28
- Follow-up target: 172.20.10.1, which the operator identified as their own device and authorised for testing.
- 172.20.10.2 appeared in host discovery but was not separately assessed in the supplied results.
- Testing was limited to discovery and service identification. No exploitation, brute forcing, or credential attacks were performed.

Only scan systems you own or have explicit permission to assess. Confirm that every device on a virtual network is within scope before testing.

## Exercises completed

| Exercise | Command | Observed result |
|---|---|---|
| Version check | `nmap --version` | Nmap 7.98 on x86_64 Kali Linux |
| Local TCP port discovery | `nmap 127.0.0.1` | Host up; 1,000 common TCP ports scanned; all 1,000 closed |
| Local service detection | `sudo nmap -sV 127.0.0.1` | No open ports; no services identified |
| Host discovery | `sudo nmap -sn 172.20.10.0/28` | 3 hosts up: 172.20.10.1, 172.20.10.2, 172.20.10.4 |
| TCP service detection | `sudo nmap -sV 172.20.10.1` | Ports 21/tcp, 53/tcp, and 62078/tcp reported open |

## Terminal evidence

The following is a recreated terminal-style summary made from the operator's pasted command output. It is **not an original screenshot or raw scan log**.

![Recreated Nmap terminal evidence](nmap_terminal_evidence_recreated.png)

For stronger portfolio evidence, add genuine screenshots captured directly from Kali and clearly label them as original terminal captures.

## Repository layout

- `reports/nmap-assessment-report.md` — methodology, observations, limitations, and recommended follow-up.
- `nmap_terminal_evidence_recreated.png` — recreated visual summary, not an original screenshot.

## Key limitations

- A closed port is not proof that a host is secure.
- An open port is not automatically a vulnerability.
- Nmap's `ftp?` identification is tentative and was not confirmed.
- Port 53 returned a DNS response indicating NXDOMAIN for the probe; this does not establish a DNS vulnerability.
- `tcpwrapped` on port 62078 does not identify the underlying application.
- Hosts that did not respond to discovery probes may still exist.
- Results describe the scan time and configuration only.

## Next steps

1. Capture genuine screenshots directly from Kali if possible.
2. Verify the purpose of the detected services using the device's authorised administration interface or documentation.
3. Update this report only with verified findings and evidence.
