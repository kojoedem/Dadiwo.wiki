Welcome to the Dadiwo wiki!

<html><head></head><body><h1>🛡️ Dadiwoo Cyber Range Wiki</h1><blockquote><p><strong>A lightweight, portable cybersecurity training environment for practical network and application security labs.</strong></p></blockquote><hr><h2>🧭 Documentation</h2><h3>🚀 Getting Started</h3><ul><li><p><a>Getting Started</a></p></li><li><p><a>Installation</a></p></li><li><p><a>Docker Deployment</a></p></li><li><p><a>Network Deployment</a></p></li></ul><h3>🏗️ Architecture</h3><ul><li><p><a>Architecture</a></p></li><li><p><a>Control Plane</a></p></li><li><p><a>Mini DNS</a></p></li><li><p><a>Security Model</a></p></li></ul><hr><h2>🧪 Cyber Labs</h2>
Lab | Description
-- | --
🏧 ATM Lab | Banking and ATM security scenarios
🏦 Banking Lab | Web and API security scenarios
🌐 ISP Lab | ISP/network security scenarios
🎓 University Lab | Educational institution security scenarios
🛒 E-Commerce Lab | E-commerce application security
📱 Mobile Lab | Mobile and Bluetooth security

<hr><h2>🔬 Lab Exercises</h2><h3>Reconnaissance &amp; Enumeration</h3><ul><li><p><a>Reconnaissance</a></p></li><li><p><a>Network Scanning</a></p></li><li><p><a>Service Enumeration</a></p></li></ul><h3>Web Application Security</h3><ul><li><p><a>SQL Injection</a></p></li><li><p><a>Command Injection</a></p></li><li><p><a>IDOR / BOLA</a></p></li><li><p><a>Cross-Site Scripting</a></p></li><li><p><a>File Upload</a></p></li><li><p><a>Business Logic</a></p></li></ul><h3>Network &amp; Wireless Security</h3><ul><li><p><a>Wireshark &amp; Traffic Analysis</a></p></li><li><p><a>Bluetooth Security</a></p></li></ul><hr><h2>🛠️ Tools &amp; Environments</h2><ul><li><p><a>Kali Linux</a></p></li><li><p><a>Wireshark</a></p></li><li><p><a>GNS3 / EVE-NG / PNETLab</a></p></li><li><p><a>Docker</a></p></li></ul><hr><h2>🛡️ Defensive Security</h2><p>Learn how to move beyond exploitation and investigate, detect, and mitigate attacks.</p><ul><li><p><a>Defensive Security</a></p></li><li><p><a>Traffic Analysis</a></p></li><li><p><a>Detection &amp; Monitoring</a></p></li><li><p><a>Incident Investigation</a></p></li></ul><hr><h2>🧑‍🏫 Training</h2><h3>Instructor</h3><ul><li><p><a>Instructor Guide</a></p></li><li><p><a>Lab Prepa</a></p></li></ul></body></html>

<html><head></head><body><h1>🛡️ Dadiwoo Cyber Range</h1><p><strong>Lightweight, portable cybersecurity training infrastructure for network and security laboratories.</strong></p><p>Dadiwoo Cyber Range is an open-source, container-based cybersecurity training platform designed to provide realistic security laboratories without requiring large vulnerable virtual machines.</p><p>Instead of deploying an entire vulnerable operating system for every exercise, Dadiwoo uses lightweight microservices that simulate applications and services found in real organizations.</p><p>This makes it possible to build practical cybersecurity labs on:</p><ul><li><p>Docker</p></li><li><p>Ubuntu Server</p></li><li><p>GNS3</p></li><li><p>EVE-NG</p></li><li><p>PNETLab</p></li><li><p>Proxmox</p></li><li><p>Kali Linux</p></li><li><p>Standard Linux systems</p></li></ul><h2>🎯 Project Goals</h2><p>Dadiwoo is built around three primary principles:</p><h3>Lightweight</h3><p>Cybersecurity laboratories should be able to run on laptops and small home labs.</p><h3>Realistic</h3><p>Labs should simulate real-world applications, organizations, services, and security weaknesses.</p><h3>Portable</h3><p>The same laboratory should be usable across different virtualization, networking, and container platforms.</p><h2>🏗️ How Dadiwoo Works</h2><p>A typical Dadiwoo deployment consists of:</p><pre><code class="language-text">                    Kali Linux
                 Security Analyst
                       │
                       │ HTTP / DNS
                       ▼
              ┌───────────────────┐
              │  Dadiwoo Host     │
              │                   │
              │  Control Plane    │
              │     :9000         │
              │        │          │
              │        ▼          │
              │  Lab Services     │
              │                   │
              │ ┌─────┐ ┌──────┐ │
              │ │ ATM │ │ Bank │ │
              │ └─────┘ └──────┘ │
              │                   │
              │ ┌─────┐ ┌──────┐ │
              │ │ ISP │ │School│ │
              │ └─────┘ └──────┘ │
              │                   │
              │ ┌─────┐ ┌──────┐ │
              │ │Shop │ │Mobile│ │
              │ └─────┘ └──────┘ │
              └───────────────────┘
</code></pre><p>The Control Plane provides centralized management of the laboratory services, while the individual microservices provide the security targets.</p><h2>🧪 Current Labs</h2>
Lab | Domain | Port | Security Topics
-- | -- | -- | --
ATM | atm.lab | 8080 | IDOR, BOLA, Logic Flaws
Banking | bank.lab | 8081 | SQL Injection, XSS
ISP | isp.lab | 8082 | Command Injection, Network Security
University | school.lab | 8083 | IDOR, File Upload
E-Commerce | shop.lab | 8084 | Price Tampering, Logic Flaws
Mobile | mobile.lab | 8085 | Bluetooth, API Security

<h2>🔬 What Can You Learn?</h2><p>Dadiwoo can be used to practice:</p><ul><li><p>Network reconnaissance</p></li><li><p>Service enumeration</p></li><li><p>Web application security</p></li><li><p>SQL injection</p></li><li><p>Cross-site scripting</p></li><li><p>Command injection</p></li><li><p>IDOR / BOLA</p></li><li><p>File upload vulnerabilities</p></li><li><p>Business logic vulnerabilities</p></li><li><p>API security</p></li><li><p>Bluetooth security concepts</p></li><li><p>Packet capture and analysis</p></li><li><p>Defensive monitoring</p></li></ul><h2>🧑‍💻 Who Is It For?</h2><p>Dadiwoo is intended for:</p><ul><li><p>Cybersecurity students</p></li><li><p>Network engineers</p></li><li><p>Security engineers</p></li><li><p>Penetration testers</p></li><li><p>SOC analysts</p></li><li><p>Instructors</p></li><li><p>CTF/lab developers</p></li><li><p>Home-lab enthusiasts</p></li></ul><h2>⚠️ Safety</h2><p>Dadiwoo contains intentionally vulnerable applications.</p><p>Run the platform only in an isolated laboratory or otherwise controlled environment. Do not expose vulnerable services directly to the public Internet.</p><h2>🚀 Start Here</h2><p>New users should follow this order:</p><ol><li><p>[Getting Started]</p></li><li><p>[Installation]</p></li><li><p>[Architecture]</p></li><li><p>[Control Plane]</p></li><li><p>[Mini DNS]</p></li><li><p>[Cyber Labs]</p></li><li><p>[Lab Exercises]</p></li><li><p>[Kali Linux]</p></li><li><p>[Wireshark]</p></li><li><p>[Creating Your Own Lab]</p></li></ol><hr><p><strong>Dadiwoo Cyber Range</strong></p><p><em>Build. Attack. Analyze. Defend. Learn.</em></p></body></html>

ATM Lab
│
├── Scenario
├── Learning Objectives
├── Application Architecture
├── Accounts
├── Endpoints
├── Vulnerabilities
├── Beginner Exercises
├── Intermediate Exercises
├── Advanced Exercises
├── Detection
└── Mitigation

# Exercise: Identifying an IDOR Vulnerability

## 🎯 Objective

Identify and demonstrate an Insecure Direct Object Reference (IDOR) vulnerability in the Dadiwoo ATM application.

## 🧠 Background

IDOR occurs when an application exposes an internal object identifier without properly verifying whether the requesting user is authorized to access that object.

## 🧪 Environment

**Target:**

```text
http://atm.lab:8080
```

**Attacker:**

```text
Kali Linux
```

## 🔍 Task

1. Log into the ATM application.
2. Identify the account or transaction identifier used by the application.
3. Capture the request using browser developer tools or Burp Suite.
4. Modify the identifier.
5. Observe whether another user's information becomes accessible.
6. Document the security impact.

## 🛠️ Recommended Tools

* Browser Developer Tools
* Burp Suite
* curl
* HTTPie
* Wireshark

## 📊 Evidence

Students should record:

* Original request
* Modified request
* Server response
* Affected object
* Security impact

## 🛡️ Defensive Considerations

Explain how the application should verify authorization before returning the requested object.

## ✅ Completion Criteria

The exercise is complete when the student can:

* Explain IDOR.
* Identify the vulnerable parameter.
* Demonstrate unauthorized object access.
* Explain the security impact.
* Describe an appropriate mitigation.
