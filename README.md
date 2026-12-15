<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="logo.png">
    <img src="logo.png" width="260" alt="Air Shield Logo">
  </picture>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Air_Shield-v1.0-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Kali_Linux-Supported-557C94?style=for-the-badge&logo=kalilinux" />
  <img src="https://img.shields.io/badge/Zorin_OS-Supported-15A6F0?style=for-the-badge&logo=linux" />
  <img src="https://img.shields.io/badge/Windows-Supported-0078D6?style=for-the-badge&logo=windows" />
  <img src="https://img.shields.io/badge/Bash-Scripting-green?style=for-the-badge&logo=gnubash" />
  <img src="https://img.shields.io/badge/Security-Audit-red?style=for-the-badge" />
</p>

<h1 align="center">🛡️ AIR SHIELD</h1>
<h3 align="center">Apne WiFi Ko Hack Hone Se Bachao | WiFi Security Audit Tool</h3>

<p align="center">
  <b>⚠️ Only For Educational Purpose | Tested Only On My Own Router In Isolated Lab ⚠️</b><br>
  <b>Do not use on any network you do not own or do not have written permission for.</b>
</p>

---

## 🎯 Air Shield Kya Hai?

Aaj bhi bahut log apne router me `12345678` jaisa weak password rakhte hai.

**Air Shield** ek Bash based tool hai jo apne hi router ki security ko audit karke batata hai ki tumhara WiFi kitna safe hai aur kaha se weak hai.

Ye todne ke liye nahi, **bachane ke liye** banaya gaya hai.

## ✨ Features

| Feature | Kaam |
| :--- | :--- |
| 🛡️ **Automated Audit** | Ek command me poora security check |
| 📶 **WPA2 / WPA3 Check** | Router kis security pe hai, ye batata hai |
| 🔑 **Password Strength Check** | Password weak hai ya strong, ye batata hai |
| 📡 **WPS Check** | WPS On hai ya Off, ye batata hai |
| 💡 **Smart Suggestion** | Last me batata hai - WPA3 On karo, Strong Password rakho |
| 💻 **Cross Platform** | Kali Linux, Zorin OS aur Windows (WSL) pe chalta hai |

## 🧠 Maine Kya Seekha?

* ✅ Bash Scripting - `read`, `echo`, `if-else`, functions
* ✅ Linux Terminal aur File Handling
* ✅ WiFi Security - WPA2 vs WPA3 ka difference
* ✅ Password Auditing ka concept
* ✅ Kali Linux aur Windows WSL ka use

## 🛠️ Tech Stack

<p>
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white" />
  <img src="https://img.shields.io/badge/Kali_Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white" />
  <img src="https://img.shields.io/badge/Zorin_OS-15A6F0?style=flat-square&logo=zorin&logoColor=white" />
  <img src="https://img.shields.io/badge/Windows-0078D6?style=flat-square&logo=windows&logoColor=white" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" />
  <img src="https://img.shields.io/badge/Security-FF0000?style=flat-square&logo=hackthebox&logoColor=white" />
</p>

## 💻 Supported OS

| OS | Status |
| :--- | :--- |
| 🐉 **Kali Linux** | ✅ Fully Supported |
| 🐧 **Zorin OS / Ubuntu** | ✅ Fully Supported |
| 🪟 **Windows 10 / 11** | ✅ Supported via WSL / Git Bash |

## ⚙️ Installation

### 🔹 For Kali Linux / Zorin OS / Ubuntu

```bash
git clone https://github.com/BAIBHAVHACKER/Air-Shield.git
cd Air-Shield
chmod +x air-shield.sh
./air-shield.sh
