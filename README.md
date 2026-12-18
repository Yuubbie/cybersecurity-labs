# Cybersecurity Labs 🛡️


Hey 👋 I'm **Ubong Emmanuel James** — full-stack developer by day, cybersecurity student by... also day (and a good number of nights).


This repo is my hands-on lab work. Not slides. Not theory I pasted off some blog.

Actual networks I built, systems I poked at, and weaknesses I hunted down and fixed — because security is one of those things you only really learn by *doing* it.


Everything here was done on safe, isolated setups using made-up ("synthetic") data.

No real people. No real patient records. Nothing live, nothing dangerous. Just me, learning the craft properly.


---


## What's inside

Every folder has a full report (PDF) you can open and read right here on GitHub.


### 🌐 Network Security Lab

Built a small company network in Cisco Packet Tracer — then locked it down.

Set up DNS and an HTTPS web server, followed the traffic to show how someone on the network could snoop on plain HTTP, then forced everything over encrypted HTTPS.

Finished by securing the switch with port security and running a "rogue laptop" intrusion test to watch the defence kick in and shut the attacker out.

→ `network-security-lab/`


### 🛡️ Enterprise Security Assessment

A full security assessment for a 110-person online education company.

Sorted every asset into buckets (data, software, hardware, network), lined up the real threats against the actual weaknesses, and designed a layered defence plan — encryption, zero-trust access, MFA, network segmentation, device management, the lot.

→ `enterprise-security-assessment/`


### ⚙️ System Audit Automation

Why click through 20 screens when PowerShell can do it for you?

Scripted a full Windows health check — CPU, memory, disk, running processes — into one clean, repeatable report. The kind of thing a sysadmin actually wants on a Monday morning.

→ `system-audit-automation/`


### 📋 Security Risk Management

The planning side of security.

Identifying risks, scoring them, and deciding what to fix first and how — so the effort goes where it actually matters instead of everywhere at once.

→ `risk-management/`


### 🏠 IoT Physical Security

Built a smart-home security network and hardened the whole thing.

Four IoT devices (webcam, siren, door, motion detector) on a WPA2/AES wireless network, each one approved with MAC filtering. Wired the siren to the door so opening it trips the alarm, then stood up an IoT registration server to monitor and control everything from one dashboard.

→ `iot-physical-security/`


### 🔐 Data Security Challenges

How do you protect a company's data at rest, in transit, and in process?

A scenario-based analysis for a PPE startup supplying hospitals — securing storage (direct-attached, NAS, cloud), locking down data on the move (wireless + site-to-site VPN), and stopping bad data-entry before it causes damage.

→ `data-security-challenges/`


### 🏫 Security Controls Implementation

A school district got breached — a student stole a teacher's login, changed his grades and killed the cameras.

I mapped out a full set of fixes across physical, technical and administrative controls, and across prevention, detection and correction — the whole 3×3 grid, from MFA and segmentation to offline backups and staff training.

→ `security-controls/`


### 🕵️ Wireshark SOC Investigation

Someone reported unusual traffic to a company server — so I opened the packet capture and ran a real SOC investigation.

Found an attacker port-scanning the server, finding SSH (port 22) open and brute-forcing it — then caught a second problem: an internal machine quietly uploading a 256 KB file out to an external server over HTTP. Read it all straight from the packets, right down to following the TCP stream, then wrote up the findings, indicators of compromise and the response plan.

→ `wireshark-soc-investigation/`


### 🔎 Web Application Security Assessment

Took a real web app, a requisition and approval platform (the system that controls how an organization raises, approves and pays for its spending), and tested it the way an attacker would. Then I opened the hood and read the actual backend code, to check the locks were real and not just painted on.

Three stages, each with more access than the last: first as a total stranger with no login, then as a logged in staff member trying to grab power I should not have, then straight into the database rules and the functions that move money, read line by line. I came in expecting a list of holes. On the server side I did not find an exploitable one, and the report shows exactly why, plus the small hardening wins and a clear roadmap for the next pass.

Client details are redacted here. This is the portfolio version.

→ `web-app-security-assessment/`


---


## Tools of the trade

Cisco Packet Tracer · Wireshark · Packet Analysis · PowerShell · Windows Administration · DNS / HTTPS / TLS · Switch Port Security · WPA2 / AES · MAC Filtering · IoT Security · Risk Assessment · Defense-in-Depth · Zero Trust · Incident Response · Web Application Security · Access Control / IDOR · Row-Level Security · Authentication Testing · HTTP Security Headers · OWASP · GRC


---


## Why this repo exists

I'm building toward a career in cybersecurity while I finish my BSc.

This is the proof-of-work — the receipts. Have a look around, and if you like how I think, let's talk. 🤝


**Ubong Emmanuel James** · Abuja, Nigeria

[Portfolio](https://ubong-emmanuel.vercel.app) · [LinkedIn](https://www.linkedin.com/in/ubong-emmanuel-james-ab485510b/)
