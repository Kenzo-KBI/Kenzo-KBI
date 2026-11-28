<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:3b0a0a,50:0b0f14,100:0a2a4a&height=230&section=header&text=KENZO-KBI&fontSize=78&fontColor=00ff9c&fontAlignY=38&desc=CYBERSECURITY%20ENGINEER%20%2F%2F%20RED%20x%20BLUE&descSize=20&descColor=e6edf3&descAlignY=60&animation=fadeIn" width="100%" alt="KENZO-KBI banner"/>

<a href="https://github.com/Kenzo-KBI">
<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=2600&pause=900&color=00FF9C&background=0B0F1400&center=true&vCenter=true&width=820&height=60&lines=%24+whoami+%3E+kenzo-kbi+%2F%2F+cybersecurity+engineer;%24+cat+%2Fetc%2Fmission+%3E+break+it.+understand+it.+defend+it.;%5B+RED+%5D+pentest+.+malware+deobfuscation+.+reverse+engineering;%5B+BLUE+%5D+dfir+.+memory+forensics+.+soc+incident+response;%5B+OK+%5D+access+granted.+welcome+to+the+lab." alt="terminal typing"/>
</a>

<br/>

![STATUS](https://img.shields.io/badge/STATUS-ONLINE-00ff9c?style=for-the-badge&labelColor=05070a)
![RED](https://img.shields.io/badge/RED_TEAM-PENTEST_%C2%B7_MALWARE_%C2%B7_RE-ff2e4d?style=for-the-badge&labelColor=05070a)
![BLUE](https://img.shields.io/badge/BLUE_TEAM-DFIR_%C2%B7_FORENSICS_%C2%B7_SOC-2f81f7?style=for-the-badge&labelColor=05070a)

<img src="https://komarev.com/ghpvc/?username=Kenzo-KBI&label=SYSTEM+ACCESSES&color=00ff9c&style=for-the-badge&labelColor=05070a" alt="visitors"/>

</div>

```text
    __ __ _______   _______   ____        __ __ ____  ____
   / //_// ____/ | / /__  /  / __ \      / //_// __ )/  _/
  / ,<  / __/ /  |/ /  / /  / / / /_____/ ,<  / __  |/ /
 / /| |/ /___/ /|  /  / /__/ /_/ /_____/ /| |/ /_/ // /
/_/ |_/_____/_/ |_/  /____/\____/     /_/ |_/_____/___/

 [ OPERATOR PROFILE ]  ::  break it . understand it . defend it
```

---

## `[ 01 ]` WHO IS BEHIND THE SCREEN

> I don't just run tools. I take things apart, watch how they break, then learn how to catch the next one.

```diff
+ BLUE  >> I hunt in memory dumps, logs and artifacts, then turn what I find into incident reports.
- RED   >> I attack in my own lab, pentest, deobfuscate malware and reverse binaries.
! GOAL  >> Think like the attacker. Work like the defender.
```

```yaml
operator : Kenzo-KBI
host_os  : Kali Linux + Windows 11 (dual-boot)   # Zsh / Bash
lab_env  : VirtualBox . Docker . pfSense . Cisco Packet Tracer
focus    :
  - DFIR & Memory Forensics
  - Malware Analysis
  - Reverse Engineering
  - SOC Operations
  - Web Pentesting        # currently starting
```

<div align="center">

<img src="https://skillicons.dev/icons?i=linux,bash,powershell,windows,python,cpp,docker,git,github,vim,vscode,md&theme=dark" alt="skills"/>

</div>

---

## `[ 02 ]` THE KILL CHAIN I WORK ON

```mermaid
flowchart LR
    A(["ARTIFACTS<br/>memory . logs . disk"]) ==> B(["RE LAB<br/>static + dynamic"])
    B ==> C(["OFFENSIVE<br/>recon . exploit . C2"])
    C ==> D(["SOC<br/>detect . map . report"])
    D -. "lessons learned" .-> A

    classDef blue fill:#0a1f3a,stroke:#2f81f7,color:#e6edf3,stroke-width:2px;
    classDef red fill:#3a0a12,stroke:#ff2e4d,color:#e6edf3,stroke-width:2px;
    class A,D blue;
    class B,C red;
```

### Incident response loop

```mermaid
flowchart LR
    A(["Alert"]) --> B(["Triage"]) --> C(["Acquire<br/>memory + disk"]) --> D(["Analyze"]) --> E(["Map to MITRE"]) --> F(["Report"])
    F -. "improve detections" .-> A

    classDef n fill:#0a1f3a,stroke:#00ff9c,color:#e6edf3,stroke-width:2px;
    class A,B,C,D,E,F n;
```

---

## `[ 03 ]` ARSENAL

<table>
<tr>
<th width="50%">🔴 RED // OFFENSE</th>
<th width="50%">🔵 BLUE // DEFENSE</th>
</tr>
<tr>
<td valign="top">

| Phase | Weapon |
|:--|:--|
| Recon | `Nmap` |
| Web | `Burp Suite` |
| Exploit | `Metasploit` |
| C2 | `Havoc` |
| Creds | `Hydra` |

</td>
<td valign="top">

| Phase | Weapon |
|:--|:--|
| Memory | `Volatility 3` |
| Endpoint | `Velociraptor` |
| Disk | `FTK Imager` `Autopsy` `SleuthKit` |
| Network | `Wireshark` |
| Windows | `Event Viewer` `Regedit` |

</td>
</tr>
<tr>
<th colspan="2">🧬 REVERSE ENGINEERING LAB</th>
</tr>
<tr>
<td colspan="2" align="center">

`Ghidra` · `IDA Pro` · `x32dbg` · `x64dbg` · `Jadx-gui`

</td>
</tr>
<tr>
<th colspan="2">🧪 LAB INFRA</th>
</tr>
<tr>
<td colspan="2" align="center">

`VirtualBox` · `Docker` · `pfSense` · `Cisco Packet Tracer` · `Kali + Windows 11 (dual-boot)`

</td>
</tr>
</table>

---

## `[ 04 ]` MISSION LOG

```mermaid
flowchart LR
    A["Kali Linux"] --> B["Networking<br/>Cisco . Firewalls"] --> C["Windows Security<br/>+ Forensics"] --> D["Reverse<br/>Engineering"] --> E["Malware<br/>Virology"] --> F["Web<br/>Pentesting"]

    classDef done fill:#0a3a22,stroke:#00ff9c,color:#e6edf3,stroke-width:2px;
    classDef now fill:#3a2e0a,stroke:#f2cc60,color:#e6edf3,stroke-width:3px;
    classDef next fill:#1a1f27,stroke:#6e7681,color:#8b949e,stroke-dasharray:5 5;
    class A,B,C done;
    class D now;
    class E,F next;
```

```text
[x] Kali Linux ........................ DONE
[x] Networking / Cisco / Firewalls .... DONE
[x] Windows security + Forensics ...... DONE
[>] Reverse Engineering ............... IN PROGRESS
[ ] Malware Analysis / Virology ....... QUEUED
[ ] Web Pentesting .................... QUEUED
```

---

## `[ 05 ]` CLASSIFIED // FIELD NOTES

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

Flow: **profile the image → list processes → look for odd parents → check network → check injected memory → dump and analyze.**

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

---

## `[ 06 ]` TRAINING GROUNDS

<div align="center">

[![TryHackMe](https://img.shields.io/badge/TryHackMe-212C42?style=for-the-badge&logo=tryhackme&logoColor=white)](https://tryhackme.com)
[![HackTheBox](https://img.shields.io/badge/HackTheBox-9FEF00?style=for-the-badge&logo=hackthebox&logoColor=black)](https://www.hackthebox.com)
[![CyberDefenders](https://img.shields.io/badge/CyberDefenders-0A2A4A?style=for-the-badge&logoColor=white)](https://cyberdefenders.org)
[![LetsDefend](https://img.shields.io/badge/LetsDefend-2f81f7?style=for-the-badge&logoColor=white)](https://letsdefend.io)
[![MITRE](https://img.shields.io/badge/MITRE_ATT%26CK-ff2e4d?style=for-the-badge&logoColor=white)](https://attack.mitre.org)

</div>

---

## `[ 07 ]` JOIN THE OPERATION

Looking for people who like breaking things and fixing them:

- 🏴 **CTF teammates**, let's play together
- 🧬 **Malware / RE** study partners, sharing samples and writeups
- 🛡️ **SOC / DFIR** learners, comparing playbooks and detections
- 🤝 **Collaboration** on open-source security tools and lab notes

```text
> star this profile ........ show the signal
> open an issue ............ pitch an idea
> ping me .................. let's build something
```

<div align="center">

[![Telegram](https://img.shields.io/badge/TELEGRAM-@your_username-26A5E4?style=for-the-badge&logo=telegram&logoColor=white&labelColor=05070a)](https://t.me/your_username)
[![LinkedIn](https://img.shields.io/badge/LINKEDIN-connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=05070a)](https://linkedin.com/in/your-profile)
[![Email](https://img.shields.io/badge/EMAIL-contact-ff2e4d?style=for-the-badge&logo=gmail&logoColor=white&labelColor=05070a)](mailto:your@email.com)

<br/>

<img src="https://github-readme-stats.vercel.app/api?username=Kenzo-KBI&show_icons=true&theme=github_dark&hide_border=true&bg_color=05070a&title_color=00ff9c&icon_color=ff2e4d&text_color=c9d1d9" height="165" alt="stats"/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Kenzo-KBI&layout=compact&theme=github_dark&hide_border=true&bg_color=05070a&title_color=00ff9c&text_color=c9d1d9" height="165" alt="top languages"/>

<br/>

<img src="https://github-readme-streak-stats.herokuapp.com/?user=Kenzo-KBI&theme=github-dark-blue&hide_border=true&background=05070a&ring=00ff9c&fire=ff2e4d&currStreakLabel=00ff9c" height="165" alt="streak"/>

<br/><br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=Kenzo-KBI&bg_color=05070a&color=00ff9c&line=ff2e4d&point=ffffff&area=true&hide_border=true" width="95%" alt="activity graph"/>

<br/>

<img src="https://github-profile-trophy.vercel.app/?username=Kenzo-KBI&theme=onedark&no-frame=true&no-bg=true&row=1&column=7" alt="trophies"/>

<br/><br/>

<sub>All offensive work is performed only in isolated labs and authorized environments.</sub>

<br/><br/>

```text
 >> "Break it to understand it. Defend it to make it matter." <<
 root@kenzo-kbi:~# _
```

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0a2a4a,50:3b0a0a,100:0b0f14&height=110&section=footer" width="100%" alt="footer"/>

</div>
