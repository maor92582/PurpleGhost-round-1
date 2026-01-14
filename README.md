# 🏴‍☠️ PurpleGhost Arena - Round 1

![Status](https://img.shields.io/badge/Status-Active_Development-orange)
![Red Team](https://img.shields.io/badge/Red_Team-C%23_.NET-red)
![Blue Team](https://img.shields.io/badge/Blue_Team-Python_FastAPI-blue)

## 📖 About The Project

**PurpleGhost Arena** is a Breach & Attack Simulation (BAS) platform designed to simulate a real-world cyber warfare scenario between an attacker and a defender.

The project is built as a competitive learning environment ("Cyber Range") where two teams operate simultaneously:
1.  **Red Team:** Develops offensive capabilities (Malware/Implant).
2.  **Blue Team:** Develops defensive infrastructure (C2 Server & EDR).
3.  **The Referee:** A neutral real-time dashboard that scores the match based on successful attacks vs. successful detections.

---

## 🏗️ Architecture (Round 1)

In this phase (Jan - Feb 2026), roles are assigned as follows:

### 🔴 Red Team (The Attacker)
* **Component:** `PurpleGhost Agent`
* **Language:** C# (.NET Console App)
* **Capabilities:**
    * **Reconnaissance:** Host, User, & Network discovery.
    * **C2 Communication:** Encrypted HTTP/S communication with the server.
    * **Payloads:** Ransomware simulation (AES Encryption) & Data Exfiltration.
    * **Evasion:** Antivirus evasion techniques & Registry Persistence.

### 🔵 Blue Team (The Defender)
* **Component:** `C2 Server` & `GhostDefender`
* **Language:** Python (FastAPI) & Scripting
* **Capabilities:**
    * **Infrastructure:** REST API for managing bots and receiving heartbeats.
    * **Defense:** "GhostDefender" script monitoring file system (Integrity Monitoring) and process behavior.
    * **Analysis:** Logging and identifying anomalies in network traffic.

### ⚖️ The Referee (Shared)
* **Component:** `Arena Dashboard`
* **Stack:** HTML5, CSS3, JavaScript (Fetch API).
* **Function:** Visualizes the battle. Points are awarded for successful exfiltration (Red) or successful blocking (Blue).

---

## 📂 Project Structure

```text
PurpleGhost/
├── Agent/              # Red Team Source Code (C#)
│   ├── Program.cs
│   └── Modules/        # Crypter, Stealer, Spreader
│
├── Server/             # Blue Team Source Code (Python)
│   ├── main.py         # FastAPI Entry Point
│   ├── defender.py     # EDR Logic
│   └── database.py     # SQLite/Postgres
│
└── Referee/            # Shared Web Dashboard
    ├── index.html
    └── script.js
