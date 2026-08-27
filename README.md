# 🛒 Case #3: Guest Wi‑Fi Reconnaissance – Shopping Mall

**Date:** August 2026  
**Objective:** Evaluate the security posture of a public guest Wi‑Fi network and identify exposed services and potential vectors.

---

## 🧰 Tools

- Termux (Android)
- nmap, ping, curl, telnet, nc, dig

---

## 📋 Tasks

- Connect to the guest network.
- Identify gateway and local subnet.
- Detect open ports and running services.
- Probe non‑standard ports.
- Verify proxy functionality and external IP exposure.

---

## 🧠 Outcome

- Gateway identified as MikroTik RouterOS.
- Multiple open ports found, including HTTP, DNS, Winbox, and a working HTTP proxy.
- Proxy confirmed to forward traffic to an external public IP.
- Client isolation active – no other devices were visible in the network.

---

## 📎 Status

Completed. No access was performed. Data collected for educational and research purposes.
