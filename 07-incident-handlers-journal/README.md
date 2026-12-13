# Documenting incidents with an incident handler's journal

**Status:** Complete

**Course:** Google Cybersecurity Professional Certificate, Course 6: Sound the Alarm: Detection and Response

## Scenario
The incident handler's journal is used to record findings after completing an activity and to take notes on cybersecurity tools and concepts. In this journal, I documented two incident scenarios (a ransomware incident at a healthcare clinic and a phishing alert at a financial services company) using the 5 W's, and recorded hands-on practice with tcpdump and Suricata.

## What I did
- Documented the initial details of a ransomware incident at a small U.S. primary-care clinic during the Detection and Analysis phase of the NIST Incident Response Lifecycle.
- Investigated a phishing alert involving a password-protected spreadsheet attachment, confirming the file hash was malicious with VirusTotal, across the Detection and Analysis and early Containment phases.
- Used tcpdump to list network interfaces and capture packets for analysis.
- Explored Suricata signatures and logs to understand how network intrusion detection rules identify threats.
- Completed the journal's reflection questions.

## Journal entries

### Entry 1 (December 12, 2026)
**Description:** Documented initial details of a ransomware incident at a healthcare clinic involving a phishing email with a malicious attachment that encrypted files and displayed a ransom note. This investigation occurred during the Detection and Analysis phase of the NIST Incident Response Lifecycle.

**Tool(s) used:** None (initial documentation)

| The 5 W's | |
|---|---|
| Who | Organized group of unethical hackers targeting healthcare. |
| What | Phishing email with malicious attachment deployed ransomware, encrypting critical files. |
| When | Tuesday morning ≈ 9:00 a.m. |
| Where | Small U.S. primary-care clinic (employee computers and network). |
| Why | Attackers sought financial gain through ransom payment. |

**Additional notes:** Confirmed need to check for offline backups and whether patient data was exfiltrated.

### Entry 2 (December 13, 2026)
**Description:** Investigated a phishing alert involving a password-protected spreadsheet attachment that executed a malicious payload. File hash was confirmed malicious via VirusTotal. This work spanned Detection and Analysis and early Containment phases.

**Tool(s) used:** VirusTotal

| The 5 W's | |
|---|---|
| Who | Attacker using Flagpro/Fragtor backdoor (DarkHotel-related). |
| What | Employee opened malicious attachment; unauthorized executables were created. |
| When | 1:11–1:20 p.m. on the day of the alert. |
| Where | Employee's computer at a financial services company. |
| Why | Credential theft and backdoor access via phishing. |

**Additional notes:** Recommended endpoint isolation, hash/domain blocking, and credential reset.

### Entry 3 (December 13, 2026)
**Description:** Used tcpdump to identify available network interfaces and capture packets for analysis. Demonstrated command-line packet capture techniques during hands-on lab activities.

**Tool(s) used:** tcpdump

**The 5 W's:** N/A

**Additional notes:** Practiced options such as `-D` (list interfaces), `-i` (specify interface), and `-w` (write to pcap file).

### Entry 4 (December 13, 2026)
**Description:** Explored Suricata signatures and logs to understand how network intrusion detection rules identify threats. Reviewed signature components including headers and rule options.

**Tool(s) used:** Suricata

**The 5 W's:** N/A

**Additional notes:** Learned that the `#` symbol denotes comments and that the flow option can match traffic direction.

## Reflections

**Were there any specific activities that were challenging for you? Why or why not?**
Packet capture with tcpdump was initially challenging because of the command-line syntax and interpreting raw output. Once I practiced the common options, it became clearer how the tool supports quick investigations.

**Has your understanding of incident detection and response changed since taking this course?**
Yes. I now see incident response as a structured, cyclical process rather than just reacting to alerts. Documenting the 5 W's and following playbooks helps ensure consistent and thorough handling of incidents.

**Was there a specific tool or concept that you enjoyed the most? Why?**
I enjoyed using VirusTotal to investigate file hashes the most. Seeing real-time vendor detections and behavioral insights made the connection between indicators of compromise and actual threats very concrete.

## Skills demonstrated
- Documenting incidents with the 5 W's (who, what, when, where, why)
- Working within the NIST Incident Response Lifecycle (Detection and Analysis, Containment)
- Phishing and ransomware incident analysis
- Checking file hashes for malicious detections with VirusTotal
- Command-line packet capture with tcpdump
- Reading network intrusion detection signatures and logs with Suricata

## Files
- [Incident handler's journal (PDF)](Incident-handlers-journal.pdf)
