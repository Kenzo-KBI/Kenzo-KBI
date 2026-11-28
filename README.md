<div align="center">

<img src="assets/banner.svg" width="100%" alt="KENZO-KBI - Cybersecurity Engineer - Red x Blue"/>

<br/>

![STATUS](https://img.shields.io/badge/STATUS-ONLINE-00ff9c?style=for-the-badge&labelColor=05070a)
![RED](https://img.shields.io/badge/RED_TEAM-PENTEST_%C2%B7_MALWARE_%C2%B7_RE-ff2e4d?style=for-the-badge&labelColor=05070a)
![BLUE](https://img.shields.io/badge/BLUE_TEAM-DFIR_%C2%B7_FORENSICS_%C2%B7_SOC-2f81f7?style=for-the-badge&labelColor=05070a)

<img src="https://komarev.com/ghpvc/?username=Kenzo-KBI&label=SYSTEM+ACCESSES&color=00ff9c&style=for-the-badge&labelColor=05070a" alt="visitors"/>

<br/><br/>

<img src="assets/dossier.svg" width="100%" alt="Operator dossier"/>

<br/><br/>

<img src="assets/terminal.svg" width="100%" alt="Terminal"/>

</div>

<br/>

<img src="assets/h01.svg" width="100%" alt="01 - The code I live by"/>

> *"Every system I break in my lab is a system I can protect in the real world."*

Behind every breach there is a person: a student who lost their work, a small business that lost its customers, a family that lost its photos. I study attacks so I can be the one who sees them coming.

```diff
+ BLUE  >> I hunt in memory dumps, logs and artifacts, then turn what I find into incident reports.
- RED   >> I attack in my own lab, pentest, deobfuscate malware and reverse binaries.
! GOAL  >> Think like the attacker. Work like the defender.
```

```text
 THE OATH
 ----------------------------------------------------------
 I break only what I own, or what I am allowed to break.
 I learn the attack so I can stop the next one.
 I write everything down. A lesson not documented is lost.
 I stay curious. I stay humble. I stay ethical.
 ----------------------------------------------------------
```

<br/>

<img src="assets/h02.svg" width="100%" alt="02 - The loop I run"/>

<div align="center">
<img src="assets/killchain.svg" width="100%" alt="Kill chain loop: artifacts, RE lab, offensive, SOC"/>
</div>

<details>
<summary><b>Incident response loop (click)</b></summary>

```mermaid
flowchart LR
    A(["Alert"]) --> B(["Triage"]) --> C(["Acquire<br/>memory + disk"]) --> D(["Analyze"]) --> E(["Map to MITRE"]) --> F(["Report"])
    F -. "improve detections" .-> A

    classDef n fill:#0a1f3a,stroke:#00ff9c,color:#e6edf3,stroke-width:2px;
    class A,B,C,D,E,F n;
```

</details>

<br/>

<img src="assets/h03.svg" width="100%" alt="03 - Arsenal"/>

<div align="center">
<img src="assets/arsenal.svg" width="100%" alt="Arsenal: red team, blue team, reverse engineering lab, infrastructure"/>

<br/>

<img src="https://skillicons.dev/icons?i=linux,bash,powershell,windows,python,cpp,docker,git,github,vim,vscode,md&theme=dark" alt="skills"/>
</div>

<br/>

<img src="assets/h04.svg" width="100%" alt="04 - Training pipeline"/>

<div align="center">
<img src="assets/mission.svg" width="100%" alt="Training pipeline: Kali, networking, Windows + forensics, reverse engineering, malware, web pentesting"/>
</div>

<br/>

<img src="assets/h05.svg" width="100%" alt="05 - Classified field notes"/>

> Click a folder to declassify.

<details>
<summary><b>🔵 Windows Event IDs I check first</b></summary>

<br/>

| Event ID | Log | Meaning |
|:--|:--|:--|
| `4624` | Security | Successful logon |
| `4625` | Security | Failed logon |
| `4672` | Security | Special privileges assigned (admin-level logon) |
| `4688` | Security | New process created |
| `4698` | Security | Scheduled task created |
| `4720` | Security | User account created |
| `1102` | Security | Audit log cleared |
| `7045` | System | New service installed |
| `4104` | PowerShell/Operational | Script block logging |

</details>

<details>
<summary><b>🧠 Volatility 3 quick sheet</b></summary>

<br/>

```bash
vol -f mem.raw windows.info
vol -f mem.raw windows.pslist
vol -f mem.raw windows.pstree
vol -f mem.raw windows.cmdline
vol -f mem.raw windows.netscan
vol -f mem.raw windows.dlllist --pid <PID>
vol -f mem.raw windows.malfind
vol -f mem.raw windows.filescan
```

Flow: **profile the image, list processes, look for odd parents, check network, check injected memory, dump and analyze.**

</details>

<details>
<summary><b>📡 Wireshark display filters</b></summary>

<br/>

```text
ip.addr == 10.0.0.5
tcp.flags.syn == 1 && tcp.flags.ack == 0
dns
http.request
tls.handshake.type == 1
tcp.port == 4444
frame contains "password"
```

</details>

<details>
<summary><b>🧬 x64dbg / x32dbg hotkeys</b></summary>

<br/>

| Key | Action |
|:--|:--|
| `F2` | Toggle breakpoint |
| `F7` | Step into |
| `F8` | Step over |
| `F9` | Run |
| `Ctrl+F9` | Run until return |

</details>

<details>
<summary><b>🗺️ MITRE ATT&amp;CK tactics (the order attackers move)</b></summary>

<br/>

`Reconnaissance` → `Resource Development` → `Initial Access` → `Execution` → `Persistence` → `Privilege Escalation` → `Defense Evasion` → `Credential Access` → `Discovery` → `Lateral Movement` → `Collection` → `Command and Control` → `Exfiltration` → `Impact`

</details>

<br/>

<img src="assets/h06.svg" width="100%" alt="06 - Training grounds"/>

<div align="center">

[![TryHackMe](https://img.shields.io/badge/TryHackMe-212C42?style=for-the-badge&logo=tryhackme&logoColor=white)](https://tryhackme.com)
[![HackTheBox](https://img.shields.io/badge/HackTheBox-9FEF00?style=for-the-badge&logo=hackthebox&logoColor=black)](https://www.hackthebox.com)
[![CyberDefenders](https://img.shields.io/badge/CyberDefenders-0A2A4A?style=for-the-badge&logoColor=white)](https://cyberdefenders.org)
[![LetsDefend](https://img.shields.io/badge/LetsDefend-2f81f7?style=for-the-badge&logoColor=white)](https://letsdefend.io)
[![MITRE](https://img.shields.io/badge/MITRE_ATT%26CK-ff2e4d?style=for-the-badge&logoColor=white)](https://attack.mitre.org)

</div>

<br/>

<img src="assets/h07.svg" width="100%" alt="07 - Join the operation"/>

<div align="center">
<img src="assets/transmission.svg" width="100%" alt="Incoming transmission: open slots for CTF, RE, SOC and open-source collaboration"/>

<br/><br/>

[![Telegram](https://img.shields.io/badge/TELEGRAM-@your_username-26A5E4?style=for-the-badge&logo=telegram&logoColor=white&labelColor=05070a)](https://t.me/your_username)
[![LinkedIn](https://img.shields.io/badge/LINKEDIN-connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=05070a)](https://linkedin.com/in/your-profile)
[![Email](https://img.shields.io/badge/EMAIL-contact-ff2e4d?style=for-the-badge&logo=gmail&logoColor=white&labelColor=05070a)](mailto:your@email.com)

</div>

<details>
<summary><b>📊 Telemetry (GitHub stats)</b></summary>

<br/>

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=Kenzo-KBI&show_icons=true&theme=github_dark&hide_border=true&bg_color=05070a&title_color=00ff9c&icon_color=ff2e4d&text_color=c9d1d9" height="165" alt="stats"/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Kenzo-KBI&layout=compact&theme=github_dark&hide_border=true&bg_color=05070a&title_color=00ff9c&text_color=c9d1d9" height="165" alt="top languages"/>

<br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=Kenzo-KBI&bg_color=05070a&color=00ff9c&line=ff2e4d&point=ffffff&area=true&hide_border=true" width="95%" alt="activity graph"/>

</div>

</details>

<br/>

<div align="center">

<sub>All offensive work is performed only in isolated labs and authorized environments.</sub>

<br/><br/>

<img src="assets/footer.svg" width="100%" alt="Break it to understand it. Defend it to make it matter."/>

</div>
