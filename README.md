<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1021,50:302b63,100:1e1b4b&height=220&section=header&text=MOHAMED%20FAAIZ&fontSize=46&fontColor=e2e8f0&fontAlignY=38&desc=Systems%20Programming%20%7C%20Cybersecurity%20%7C%20Reverse%20Engineering&descSize=17&descAlignY=58" width="100%" alt="Mohamed Faaiz — Systems Programming | Cybersecurity | Reverse Engineering"/>

**Understanding software at the level where it actually runs.**

</div>

## About

I'm an engineer building depth in systems programming and cybersecurity. I like working close to the machine, where memory, system interfaces, packets and instructions are visible, and turning that understanding into tools that make systems easier to inspect and harder to break.

```text
focus      systems programming · cybersecurity · reverse engineering
studying   Linux internals · memory management · networking · x86 assembly
building   system information tool (C11) · SonarSense · BioPot-AI
```

**How I approach engineering**

- Read the machine before abstracting it: learn what the OS, CPU and network actually do.
- Build from first principles to learn; rely on vetted libraries when it matters, especially in cryptography.
- Think like an attacker so the defense is built on real threat models.

> *"A compiled binary is just an unread story."*

## Technical Interests

<table>
<tr>
<td width="50%" valign="top">

**Systems**
- Linux internals (`/proc`, `/sys`)
- C/C++ and memory management
- Modular program architecture
- Networking fundamentals

</td>
<td width="50%" valign="top">

**Security**
- Network and intrusion detection
- Web application defense
- Cryptography: study and design
- Offensive security fundamentals

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Reverse Engineering**
- x86 assembly (NASM)
- Reading disassembly
- Malware analysis (study stage)

</td>
<td width="50%" valign="top">

**Applied ML**
- PyTorch model development
- Inference optimization (ONNX, TensorRT)
- Anomaly detection and classification for security

</td>
</tr>
</table>

## Technology Stack

Grouped by how I actually use each tool:
![Primary](https://img.shields.io/badge/Primary-6d28d9?style=flat-square) ![Working](https://img.shields.io/badge/Working%20knowledge-4f46e5?style=flat-square) ![Familiar](https://img.shields.io/badge/Familiar-475569?style=flat-square) ![Learning](https://img.shields.io/badge/Learning-0891b2?style=flat-square)

**Languages**<br/>
![C](https://img.shields.io/badge/C-6d28d9?style=flat-square) ![C++](https://img.shields.io/badge/C++-6d28d9?style=flat-square) ![Python](https://img.shields.io/badge/Python-6d28d9?style=flat-square) ![JavaScript](https://img.shields.io/badge/JavaScript-4f46e5?style=flat-square) ![Bash](https://img.shields.io/badge/Bash-4f46e5?style=flat-square) ![x86 Assembly (NASM)](https://img.shields.io/badge/x86%20Assembly%20(NASM)-4f46e5?style=flat-square) ![Perl](https://img.shields.io/badge/Perl%20(basic)-475569?style=flat-square) ![Rust](https://img.shields.io/badge/Rust-0891b2?style=flat-square)

**Systems and tooling**<br/>
![Linux](https://img.shields.io/badge/Linux-6d28d9?style=flat-square) ![Git](https://img.shields.io/badge/Git-6d28d9?style=flat-square)

**Web and data**<br/>
![Flask](https://img.shields.io/badge/Flask-4f46e5?style=flat-square) ![SQLite](https://img.shields.io/badge/SQLite-4f46e5?style=flat-square) ![HTML/CSS](https://img.shields.io/badge/HTML%20%2F%20CSS-4f46e5?style=flat-square) ![React](https://img.shields.io/badge/React%20(basics)-475569?style=flat-square)

**Machine learning**<br/>
![PyTorch](https://img.shields.io/badge/PyTorch-4f46e5?style=flat-square) ![NumPy](https://img.shields.io/badge/NumPy-4f46e5?style=flat-square) ![Pandas](https://img.shields.io/badge/Pandas-4f46e5?style=flat-square) ![scikit-learn](https://img.shields.io/badge/scikit--learn-4f46e5?style=flat-square) ![ONNX](https://img.shields.io/badge/ONNX-0891b2?style=flat-square) ![TensorRT](https://img.shields.io/badge/TensorRT-0891b2?style=flat-square)

## Featured Projects

### Systems and Applied ML

#### Linux System Information Tool
![Status](https://img.shields.io/badge/status-in%20development-0891b2?style=flat-square)

A modular system information tool written in C11 that collects data from the Linux `/proc` and `/sys` interfaces. Implementation is ongoing.

**Stack:** `C11` · `Linux` · `/proc` · `/sys`

#### SonarSense
![Status](https://img.shields.io/badge/status-in%20progress-0891b2?style=flat-square)

Detection and segmentation of marine debris in side-scan sonar imagery. Models are built with PyTorch, using ONNX and TensorRT for optimized inference, with the NVIDIA Jetson Orin Nano as the deployment target.

**Stack:** `PyTorch` · `ONNX` · `TensorRT` · `Jetson Orin Nano`

#### BioPot-AI
![Status](https://img.shields.io/badge/status-concept%20%2F%20architecture-475569?style=flat-square)

An IoT and machine-learning system architecture for a weed-to-pot concept, currently at the design stage.

**Stack:** `IoT` · `Machine Learning`

### Security Projects

#### Web Application Firewall
![Status](https://img.shields.io/badge/status-public%20repository-6d28d9?style=flat-square)

A web application firewall that inspects incoming HTTP requests and filters malicious patterns before they reach the application.

**Stack:** `Vite` · `Django` · `SQLite`<br/>
**Repository:** [faaizxnova/Web_Application_Firewall](https://github.com/faaizxnova/Web_Application_Firewall)

#### Intrusion Management System
![Status](https://img.shields.io/badge/status-public%20repository-6d28d9?style=flat-square)

Monitors traffic and system behavior to flag unauthorized access attempts, with a machine-learning layer for anomaly detection.

**Stack:** `Vite` · `FastAPI` · `Machine Learning`<br/>
**Repository:** [faaizxnova/Intrusion](https://github.com/faaizxnova/Intrusion)

#### Matrix Cipher Engine
![Status](https://img.shields.io/badge/status-not%20yet%20published-475569?style=flat-square)

A custom encryption scheme that combines an inverse-matrix transformation with SHA-256, with a Flask backend and a simple frontend. Built as a learning exercise in cipher design, not as a replacement for vetted cryptography.

**Stack:** `Python` · `Flask` · `SHA-256` · `Linear Algebra`

#### Cipher Finder
![Status](https://img.shields.io/badge/status-private-475569?style=flat-square)

A machine-learning classifier that predicts which cryptographic algorithm likely produced a given ciphertext sample. The repository is private; a demo is available on request.

**Stack:** `Vite` · `FastAPI` · `Machine Learning`

## Currently Learning

- Linux internals and memory management in C
- Networking internals and packet-level analysis
- Reverse engineering with x86 assembly and disassembly
- Malware analysis through published write-ups
- Rust (early stage)
- Cryptographic design beyond the inverse-matrix + SHA-256 model

## GitHub Analytics

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=faaizxnova&show_icons=true&hide_border=false&title_color=a78bfa&text_color=c9d1d9&icon_color=22d3ee&bg_color=0d1021&border_color=302b63" width="49%" alt="GitHub stats"/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=faaizxnova&layout=compact&langs_count=6&title_color=a78bfa&text_color=c9d1d9&bg_color=0d1021&border_color=302b63" width="49%" alt="Top languages"/>

<img src="https://streak-stats.demolab.com?user=faaizxnova&background=0d1021&border=302b63&stroke=302b63&ring=22d3ee&fire=a78bfa&currStreakNum=e2e8f0&sideNums=e2e8f0&currStreakLabel=a78bfa&sideLabels=c9d1d9&dates=8b949e" width="70%" alt="Contribution streak"/>

</div>

## Connect

<div align="center">

<a href="https://www.linkedin.com/in/faaizxnova/"><img src="https://img.shields.io/badge/LinkedIn-302b63?style=for-the-badge" alt="LinkedIn"/></a>
<a href="mailto:faaizxnova@gmail.com"><img src="https://img.shields.io/badge/Email-302b63?style=for-the-badge" alt="Email"/></a>
<a href="https://github.com/faaizxnova"><img src="https://img.shields.io/badge/GitHub-302b63?style=for-the-badge" alt="GitHub"/></a>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e1b4b,50:302b63,100:0d1021&height=100&section=footer" width="100%" alt=""/>

</div>
