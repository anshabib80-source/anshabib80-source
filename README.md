# Anas Habib

Final-year engineering student in Menoufia, Egypt, aiming at SOC analyst roles. I work through Windows and network incidents in lab environments and write up what I found, with the evidence behind it.

I passed the Fortinet NSE 4 exam in October 2026. What follows is a record of hands-on detection work: process trees, log analysis, packet captures, and the indicators I would turn into detection rules.

---

## Certifications

| Certification | Issuer | Earned | Verify |
|---|---|---|---|
| Fortinet NSE 4 Certified in FortiOS | Fortinet | Oct 2026 | [Credly badge](https://www.credly.com/go/pnDykJTNFts48tAErPBuOw) |

## Investigations

Each repo is a full writeup with the evidence it rests on, not a summary.

- **[Tempest: DFIR Investigation](https://github.com/anshabib80-source/Tempest-Incident-Investigation)**: a compromised Windows workstation, from a malicious Word document to full host takeover. Sysmon, Windows Event Logs, EvtxECmd, Timeline Explorer, Wireshark, Brim.
- **[Web Shell Detection](https://github.com/anshabib80-source/Web-Shell-Detection)**: web shell activity on a WordPress host, found in Apache access logs and HTTP streams, including encoded payloads decoded in CyberChef.
- **[Data Exfiltration Detection](https://github.com/anshabib80-source/Data-Exfiltration-Detection)**: DNS, FTP, HTTP and ICMP exfiltration, and the network indicators that separate each one from normal traffic.
- **[MITM Attack Analysis](https://github.com/anshabib80-source/MITM-Attack-Analysis-)**: ARP and DNS spoofing, and what TLS traffic looks like from the defender's side.

Detection content written from these investigations is in **[detection-rules](https://github.com/anshabib80-source/detection-rules)**: a Sigma rule and the equivalent Splunk search for the certutil URL cache download step in the Tempest case, marked untested until I run it.

## Training

- **Fortinet Academy, FortiOS 7.6 Administrator** (FTAO cohort Forti-Tanta-6-2026, Jun to Oct 2026). Course badge: [Credly badge](https://www.credly.com/go/vrZSw6sHyhUtWGVlrN112A). Hands-on labs on SD-WAN, high availability, and diagnostics and performance.

## Projects

- **AI email summarizer** (final-year engineering project, built with a classmate): a FastAPI service that calls the Gemini API. My part was the AI and the summarization.

## Tools

Wireshark, Brim, Sysmon, Windows Event Logs and EvtxECmd, Timeline Explorer, Splunk, CyberChef, Apache and web server logs, FortiGate / FortiOS, Python.

## Contact

Open to SOC analyst roles in Egypt. The best way to reach me is here on GitHub.
