# Wireshark SOC Investigation 🕵️🦈

Wireshark · Packet Analysis · Network Intrusion Analysis · Incident Response · SSH Brute-Force · Data Exfiltration

Someone reported "weird traffic" hitting a company server — so I opened the packet capture in Wireshark to find out what was really going on.

Turned out there wasn't one problem, but two. I traced an attacker (`198.51.100.45`) scanning the server, finding the SSH door (port 22) open, then brute-forcing it. Then I caught one of our own machines quietly uploading a 256 KB file out to an external server — data walking straight out the door.

Read the handshakes, told open ports from closed ones, spotted both the scan and the exfiltration, and wrote the whole thing up as a proper incident report — with the indicators of compromise and a step-by-step response plan.

📄 **Report:** `Wireshark_SOC_Investigation_Report.pdf`
