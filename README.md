What This Project Is All About (In Plain English)

Imagine you want to protect a house from burglars. Normally, you put strong locks on the front door and hope nobody breaks in. But what if you also built a fake, empty house right next door—one that looks real from the outside, has a slightly easier lock, and is completely wired with hidden security cameras and silent alarms?

That is exactly what this project does, except in the digital world.

In this project, I built a small, private security lab on my own computer. It has two main parts that work together like a decoy and a security control room:

The Digital Decoy (Cowrie Honeypot)

This is a fake computer server that pretends to be a real system holding sensitive files. When an attacker (or a test run by me) tries to guess the password and break in, they actually land inside a harmless, simulated environment. They think they have successfully hacked into a real server, so they start typing commands and snooping around—without realizing that nothing they do can cause real damage, and every single keystroke is being quietly recorded.

The Security Control Room (Wazuh SIEM)

Watching raw text logs all day is impossible for a human, so the decoy is connected to a central security dashboard—think of it as a security guard’s monitor room. The moment someone connects to the fake server, fails a login, actually gets inside, or runs a command, a live alert pops up on my screen. I even created custom alarm rules so the most suspicious actions (like a successful break-in or typing commands) immediately stand out as high-priority warnings.

Why did I build this?

Cybersecurity is much easier to understand when you see how attacks actually happen. By building this system from scratch, I get to safely observe the exact steps an intruder takes after getting into a system—what passwords they try, what files they look for, and how quickly a monitoring system can catch them. It also shows how organizations connect separate systems together so that a security team doesn't just react after a break-in, but spots suspicious behavior the second it happens.

# SOC Homelab: Cowrie SSH Honeypot & Wazuh SIEM Integration

A self-hosted security monitoring lab that deploys a **Cowrie SSH honeypot** on a dedicated Ubuntu virtual machine and forwards its JSON telemetry in real time to a **Wazuh SIEM** manager for alerting and threat hunting.

> **Security Note:** All internal IP addresses, hostnames, and credentials in this documentation have been replaced with placeholders.

---

## Architecture

```text
[ Attacker / Test Client ]
           │
           │  SSH (Port 2222)
           ▼
┌──────────────────────────────┐
│   Cowrie Honeypot VM         │
│   (<HONEYPOT_IP>)            │
│                              │
│  • Cowrie (Python venv)      │
│  • Logs: cowrie.json         │
│  • Wazuh Agent (v4.9.x)      │
└──────────────┬───────────────┘
               │
               │  Encrypted Agent Comms
               ▼
┌──────────────────────────────┐
│   Wazuh SIEM Manager VM      │
│   (<SIEM_IP>)                │
│                              │
│  • Custom Rules (100200–203) │
│  • Wazuh Dashboard (HTTPS)   │
└──────────────────────────────┘
