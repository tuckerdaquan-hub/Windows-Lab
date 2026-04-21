# 🪟 Windows Fundamentals — TryHackMe

**Platform:** [TryHackMe](https://tryhackme.com) | **Rooms Completed:** Windows Fundamentals Parts 1, 2 & 3

---

## 📋 Objective

Complete the TryHackMe Windows Fundamentals learning path to build foundational knowledge of the Windows operating system as used in enterprise and cloud environments. This covers user and permission management, system configuration tools, task scheduling, event logging, resource monitoring, network diagnostics via the command line, and Windows security features — all practiced hands-on inside live Windows 10 virtual machines.

---

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| **TryHackMe** | Browser-based lab environment with guided Windows VMs |
| **File Explorer** | Navigating the file system and inspecting NTFS permissions |
| **Windows Settings** | Managing user accounts and account types |
| **System Configuration (msconfig)** | Controlling startup behavior and accessing system tools |
| **System Properties** | Configuring advanced system settings and environment variables |
| **Computer Management** | Centralized console for Task Scheduler, Event Viewer, Disk Management, and more |
| **Resource Monitor** | Real-time monitoring of CPU, memory, disk, and network usage |
| **Command Prompt (cmd.exe)** | Running network and system diagnostic commands |
| **Windows Security** | Reviewing Defender antivirus and firewall settings |

---

## ✅ Skills Learned

- Reading and interpreting NTFS file/folder permissions (Full Control, Modify, Read & Execute, Read, Write)
- Managing local user accounts and changing account types (Administrator vs. Standard User)
- Using `msconfig` to control Windows startup modes (Normal, Diagnostic, Selective)
- Navigating the System Configuration Tools tab to launch built-in system utilities
- Accessing advanced System Properties: Performance settings, User Profiles, and Environment Variables
- Using Computer Management as a centralized admin console
- Creating and managing scheduled tasks with Task Scheduler
- Navigating Event Viewer and reading Windows Logs (Application, Security, System, Setup)
- Monitoring live system performance with Resource Monitor across CPU, Memory, Network, and Disk tabs
- Running CMD commands: `whoami`, `ipconfig`, `netstat` for network and identity diagnostics
- Reviewing Windows Security: Virus & Threat Protection status and Firewall profiles (Domain, Private, Public)
- Understanding Windows Defender Firewall rules for incoming connections

---

## 📸 Step-by-Step Walkthrough

---

### Step 1 — NTFS File Permissions

**Tool:** File Explorer → Properties → Security tab

Opened the `C:\Program Files` Security tab to inspect NTFS permissions. Viewed the Groups and Users list (ALL APPLICATION PACKAGES, CREATOR OWNER, SYSTEM) and examined the permission levels assigned — Read & Execute, List Folder Contents, and Read were granted, while Full Control and Modify were not. This is how Windows controls who can access, modify, or execute files on the system.

<img width="1366" height="768" alt="Windows fundamentals (1)" src="https://github.com/user-attachments/assets/41c1dad3-1b00-4829-9fd9-939a2ea134b5" />

---

### Step 2 — Managing User Accounts

**Tool:** Settings → Accounts → Other Users

Navigated to the "Other users" settings panel and explored account type options for the "TRY HACK ME" local account. Used the **Change account type** dropdown to review the difference between **Administrator** (full system control) and **Standard User** (restricted access). Understanding these roles is fundamental to applying least-privilege principles.

<img width="1366" height="768" alt="Windows fundamentals (2)" src="https://github.com/user-attachments/assets/e024745f-51d7-4b74-a4f5-2734a1c49609" />

---

### Step 3 — System Configuration (msconfig) — General Tab

**Tool:** System Configuration (`msconfig`) → General tab

Opened System Configuration via the Start menu search. Explored the three startup selection modes: **Normal startup** (loads all drivers and services), **Diagnostic startup** (loads basic devices only — useful for troubleshooting), and **Selective startup** (custom control over which services and startup items load). This tool is commonly used when diagnosing slow boot times or service conflicts.

<img width="1366" height="768" alt="Windows fundamentals (3)" src="https://github.com/user-attachments/assets/ff6fb3ef-4221-46d7-879e-d7ce96b53b9b" />

---

### Step 4 — System Configuration Tools Tab

**Tool:** System Configuration (`msconfig`) → Tools tab

Explored the Tools tab, which acts as a quick launcher for built-in Windows system utilities. Tools listed include About Windows (`winver.exe`), Change UAC Settings, Windows Troubleshooting, **Computer Management**, **System Information**, **Event Viewer**, Programs, System Properties, and Internet Options. Selected "About Windows" and noted the direct system path `C:\Windows\system32\winver.exe`.

<img width="1366" height="768" alt="Windows fundamentals (4)" src="https://github.com/user-attachments/assets/e5ebf92d-60ae-420f-aaf2-f8c06908de71" />

---

### Step 5 — Launching msconfig from Start Menu

**Tool:** Windows Start Menu search

Demonstrated how to launch System Configuration quickly by typing `msconfig` into the Start menu search bar. The result correctly identified it as a **Desktop app** (not a Settings page), showing the difference between legacy Control Panel tools and modern Settings app entries. This is a key admin shortcut used in real-world Windows troubleshooting.

<img width="1366" height="768" alt="Windows fundamentals (5)" src="https://github.com/user-attachments/assets/e364ad16-1392-4dcb-ab24-d31ae519410a" />

---

### Step 6 — Accessing Advanced System Settings

**Tool:** Windows Start Menu search

Searched for `view advanced system settings` to locate the **System Properties → Advanced** tab via the Control Panel. This demonstrates using the search bar to access system tools quickly — a practical skill when managing remote Windows machines in cloud or enterprise environments.

<img width="1366" height="768" alt="Windows fundamentals (6)" src="https://github.com/user-attachments/assets/a1335bce-25dd-46fe-9c13-cb6c0e99951f" />

---

### Step 7 — System Properties — Advanced Tab

**Tool:** System Properties → Advanced tab

Opened the Advanced tab of System Properties to explore three key configuration areas: **Performance** (visual effects, processor scheduling, memory usage, virtual memory), **User Profiles** (desktop settings tied to sign-in), and **Startup and Recovery** (boot behavior, system failure actions, and debugging). Also located the **Environment Variables** button — critical for configuring system-wide paths used by applications and scripts.

<img width="1366" height="768" alt="Windows fundamentals (7)" src="https://github.com/user-attachments/assets/fd42501d-19e0-435b-b5a2-b770aedb9650" />

---

### Step 8 — Computer Management — Task Scheduler

**Tool:** Computer Management → System Tools → Task Scheduler

Opened Computer Management and navigated to the Task Scheduler. Reviewed the Task Scheduler Summary panel, which shows an overview of all scheduled tasks and a Task Status dashboard for the last 24 hours. Also explored the Actions panel on the right, which allows creating basic tasks, importing tasks, and viewing all running tasks — mirroring the functionality of Linux `cron` but with a GUI.

<img width="1366" height="768" alt="Windows fundamentals (8)" src="https://github.com/user-attachments/assets/1263cb4b-df1b-44b2-89c6-e4078d276327" />

---

### Step 9 — Creating a Scheduled Task

**Tool:** Computer Management → Task Scheduler → Create Basic Task Wizard

Launched the **Create Basic Task Wizard** from the Task Scheduler Actions pane. Walked through the wizard steps: Create a Basic Task → Trigger → Action → Finish. Entered a task name and description, demonstrating how to automate scripts or programs to run on a schedule — a skill directly used for automating cloud VM maintenance, backups, and deployments.

<img width="1366" height="768" alt="Windows fundamentals (9)" src="https://github.com/user-attachments/assets/18913108-ab15-42fb-9768-1593d52c8856" />

---

### Step 10 — Event Viewer Overview

**Tool:** Computer Management → System Tools → Event Viewer

Navigated to Event Viewer inside Computer Management. Reviewed the Overview and Summary panel, which aggregates administrative events from all sources. Observed the Summary of Administrative Events section, which was actively reading the OpenSSH/Admin log — showing that this machine had SSH-related administrative activity being tracked.

<img width="1366" height="768" alt="Windows fundamentals (10)" src="https://github.com/user-attachments/assets/2208f122-ae51-42e0-8248-43959d66bac8" />

---

### Step 11 — Windows Logs in Event Viewer

**Tool:** Event Viewer → Windows Logs

Drilled into the **Windows Logs** section and examined all five log categories: **Application** (989 events, 1.07 MB), **Security** (100,063 events, 64 MB — the largest, tracking logins and access), **Setup** (8 events), **System** (3,590 events, 2.07 MB), and **Forwarded Events** (0 events). The Security log's size highlights how actively Windows tracks authentication and authorization activity — essential knowledge for any security or cloud operations role.

<img width="1366" height="768" alt="Windows fundamentals (11)" src="https://github.com/user-attachments/assets/5659a6e3-a575-425f-ae4e-72eaae2af08b" />

---

### Step 12 — Resource Monitor — CPU & Overview Tab

**Tool:** Resource Monitor → Overview / CPU tab

Opened Resource Monitor and explored the **Overview** and **CPU** tabs. Observed live process data including PID, status (Running/Suspended), thread count, and CPU/average CPU usage per process. The right panel showed real-time CPU, Disk, Network, and Memory usage graphs. CPU utilization was at 2% with 100% maximum frequency — confirming a healthy, lightly loaded system.

<img width="1366" height="768" alt="Windows fundamentals (12)" src="https://github.com/user-attachments/assets/ed79a5b2-121b-485f-84d5-dac98f4db649" />

---

### Step 13 — Resource Monitor — Memory Tab

**Tool:** Resource Monitor → Memory tab

Switched to the **Memory** tab to inspect per-process memory usage including Commit (KB), Working Set (KB), Shareable (KB), and Private (KB). The Physical Memory summary bar at the bottom showed 1,430 MB in use out of 4,095 MB total installed, with 2,662 MB available. Reviewed memory states: In Use, Modified, Standby, and Free — the same breakdown used when rightsizing cloud VM instance types.

<img width="1366" height="768" alt="Windows fundamentals (13)" src="https://github.com/user-attachments/assets/ae1f229b-cf90-4a13-a8ce-54d651c2cee1" />

---

### Step 14 — Resource Monitor — Network Tab

**Tool:** Resource Monitor → Network tab

Explored the **Network** tab showing all processes with active network connections, their Send/Receive rates in bytes per second, and the specific IP addresses they were communicating with — including internal AWS EC2 addresses (`ec2.internal`). Identified `badr.exe` and `svchost.exe` as the top bandwidth consumers. This skill is directly applicable to identifying unexpected outbound connections on cloud VMs.

<img width="1366" height="768" alt="Windows fundamentals (14)" src="https://github.com/user-attachments/assets/54665d27-57c4-4584-a6c4-12cd54eb49ae" />

---

### Step 15 — Command Prompt Network Diagnostics

**Tool:** Command Prompt (`cmd.exe`) — `whoami`, `ipconfig`, `netstat`

Opened an elevated Command Prompt and ran three key network diagnostic commands:
- **`whoami`** — confirmed running as `thm-winfun2\administrator`
- **`ipconfig`** — displayed the full Windows IP configuration: IPv4 address (`10.66.165.161`), Subnet Mask, Default Gateway, DNS Suffix (`ec2.internal`), and IPv6 address
- **`netstat`** — listed all active TCP connections with local addresses, foreign addresses, and their state (`ESTABLISHED`), showing multiple HTTPS connections to internal AWS endpoints

<img width="1366" height="768" alt="Windows fundamentals (15)" src="https://github.com/user-attachments/assets/58493a05-6599-480c-9225-ac813558a316" />

---

### Step 16 — Windows Security Dashboard

**Tool:** Windows Security

Opened the **Windows Security** dashboard and reviewed the security status of the machine. Observed that **Virus & Threat Protection** was off (real-time protection disabled — as expected in a lab environment), while **Firewall & Network Protection** and **App & Browser Control** showed no action needed. Also explored the Device Security section. This view is the first place a cloud support engineer would check when responding to a security alert on a Windows VM.

<img width="1366" height="768" alt="Windows fundamentals (16)" src="https://github.com/user-attachments/assets/41e7bd9f-7cee-47da-b4cc-8d6fc7352dd1" />

---

### Step 17 — Firewall & Network Protection Profiles

**Tool:** Windows Security → Firewall & Network Protection

Navigated to the Firewall & Network Protection panel and reviewed the three network profiles: **Domain network** (Firewall on), **Private network** (Firewall on — currently active), and **Public network** (Firewall on). Also reviewed available actions: Allow an app through firewall, Network and Internet troubleshooter, Firewall notification settings, Advanced settings, and Restore firewalls to default.

<img width="1366" height="768" alt="Windows fundamentals (17)" src="https://github.com/user-attachments/assets/627ce8b5-b2d9-4893-9a15-014e16a5c833" />

---

### Step 18 — Windows Defender Firewall — Private Network Settings

**Tool:** Windows Security → Firewall & Network Protection → Private Network

Drilled into the Private Network firewall settings. Confirmed **Windows Defender Firewall is On** for the active private network ("Network 4"). Reviewed the **Incoming Connections** setting, which by default prevents all unsolicited incoming connections — a critical baseline security configuration for any Windows server, whether on-premises or in the cloud.

<img width="1366" height="768" alt="Windows fundamentals (18)" src="https://github.com/user-attachments/assets/e2944a15-50f5-46c7-9d76-2138622e958b" />

---
