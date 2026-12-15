# Nmap Network Discovery and TCP Service Assessment

## 1. Executive summary

This exercise used Nmap 7.98 on Kali Linux for local TCP port discovery, service detection, and host discovery on a directly connected virtual network. A service-detection scan was also performed against 172.20.10.1, which the operator stated is their own device and an authorised target.

The scans identified three responding hosts on the /28 subnet and three TCP ports reported open on 172.20.10.1. These are observations, not proof of exploitable vulnerabilities. No exploitation, brute-force activity, or credential testing was performed.

## 2. Scope and environment

- Scanner OS: Kali Linux
- Nmap version: 7.98
- Scanner interface: eth0
- Scanner IPv4 address: 172.20.10.4/28
- Localhost target: 127.0.0.1
- Discovery subnet: 172.20.10.0/28
- Follow-up target: 172.20.10.1
- Authorisation: operator confirmed 172.20.10.1 is their own device.
- Test type: non-exploitative host discovery and TCP service enumeration.

Confirm the virtual network's scope and ownership of all devices before further testing. The discovery results included 172.20.10.2, which was not separately assessed in the supplied evidence.

## 3. Methodology and results

### 3.1 Nmap installation verification

Command:

```bash
nmap --version
```

Observed Nmap 7.98 on platform x86_64-pc-linux-gnu.

### 3.2 Localhost TCP port discovery

Command:

```bash
nmap 127.0.0.1
```

Observed:
- Host 127.0.0.1 was up.
- 1,000 common TCP ports were scanned.
- All 1,000 scanned ports were reported closed (reset).
- No open TCP ports were reported.

Interpretation: No application accepted connections on the scanned TCP ports at the time of the test. This does not establish that the host is free of vulnerabilities or that no services exist on unscanned ports or other protocols.

### 3.3 Localhost service/version detection

Command:

```bash
sudo nmap -sV 127.0.0.1
```

Observed:
- Host was up.
- The 1,000 scanned TCP ports were reported closed.
- No open services were available for version identification.

Interpretation: Service detection did not identify services because no open TCP ports were found in the scanned range.

### 3.4 Network host discovery

Command:

```bash
sudo nmap -sn 172.20.10.0/28
```

Observed hosts:

| Address | Status | MAC/vendor information |
|---|---|---|
| 172.20.10.1 | Up | C6:2A:D0:B3:4A:64; vendor unknown |
| 172.20.10.2 | Up | 00:45:E2:74:80:C3; Nmap identified vendor as CyberTAN Technology |
| 172.20.10.4 | Up | Scanner's Kali address |

Nmap reported 16 IP addresses scanned and 3 hosts up.

Interpretation: Three hosts responded to the discovery probes. The MAC vendor label is an identification hint, not definitive proof of device make or role. Addresses not appearing in the output may simply not have responded to the probes.

### 3.5 TCP service/version detection on 172.20.10.1

Command:

```bash
sudo nmap -sV 172.20.10.1
```

Observed:

| Port | State | Service identification | Notes |
|---|---|---|---|
| 21/tcp | Open | ftp? | Tentative identification; Nmap did not confirm FTP. |
| 53/tcp | Open | domain | DNS-like response observed. The probe response included NXDOMAIN. |
| 62078/tcp | Open | tcpwrapped | Nmap could not identify the application; access may be restricted. |

Nmap reported 997 other scanned TCP ports closed.

Interpretation:
- Port 21 should be treated as an unidentified open service until confirmed through an authorised, non-invasive check.
- Port 53 responded to a DNS probe with an NXDOMAIN result. NXDOMAIN indicates that the queried name was reported as nonexistent; it is not itself evidence of a vulnerability.
- The tcpwrapped label on port 62078 is not a service identification and does not establish a security weakness.

## 4. Security assessment

The evidence confirms network reachability and three TCP ports reported open on 172.20.10.1 at the time of the scan. It does not establish whether those services are necessary, securely configured, exposed beyond the local virtual network, or vulnerable.

No severity rating is assigned because service identity, configuration, business purpose, and exposure have not been verified.

## 5. Recommended follow-up

1. Confirm the device's identity and intended role using its own administration interface or documentation.
2. Check whether FTP is intentionally enabled. If it is not needed, disable it using supported administration controls. If it is needed, verify secure authentication and encrypted transfer options; do not send credentials during this assessment.
3. Confirm that DNS on TCP/53 is expected and restrict access to trusted networks where appropriate.
4. Identify the application associated with TCP/62078 through device documentation or its authorised administration interface. Do not infer that it is malicious from the port number alone.
5. Keep device firmware and software updated using the vendor's supported process.
6. Repeat a limited scan after approved configuration changes and compare results.

## 6. Limitations

- Results reflect only the commands and ports scanned.
- The localhost scan covered Nmap's default 1,000 common TCP ports, not every TCP or UDP port.
- Host discovery only identifies hosts that responded to the probes used.
- The scan of 172.20.10.2 was not provided; no conclusions are made about its services.
- Service/version detection can be inconclusive or inaccurate.
- No vulnerability validation, exploitation, authentication testing, UDP assessment, or full configuration audit was performed.
- The scan output alone cannot establish that the target is secure or compromised.

## 7. Evidence and screenshots

Add genuine screenshots of the actual Kali terminal output to the repository's `screenshots/` directory. Suggested filenames:

- `01-nmap-version.png`
- `02-localhost-port-scan.png`
- `03-localhost-service-detection.png`
- `04-subnet-host-discovery.png`
- `05-target-service-detection.png`

Before publishing, review screenshots for passwords, public IP addresses, unrelated private information, and data belonging to other people. Do not create substitute screenshots or alter scan output in a way that changes the evidence.

## 8. Conclusion

The exercise demonstrates basic Nmap operation, local TCP port discovery, service detection, and subnet host discovery. The next useful step is to verify the purpose and configuration of the three reported open ports on 172.20.10.1 within the confirmed authorised scope, then document any validated security issues separately.
