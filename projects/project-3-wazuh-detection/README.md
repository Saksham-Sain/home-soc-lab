# Project 3: Wazuh setup and detection

**Date:** December 11, 2026

In this project I set up Wazuh as my SIEM, connected my Windows VM to it, and checked that it can actually catch attacker behavior. I also hit a few problems along the way, which I wrote down because they taught me as much as the setup itself.

## Lab setup

| Machine | IP | What it does |
|---|---|---|
| Ubuntu Server VM (`lab-server`) | 192.168.192.128 | Wazuh server (manager, indexer, dashboard), all in one |
| Windows 10 VM (`Win10-Lab`) | 192.168.192.130 | Monitored endpoint with Sysmon and the Wazuh agent |
| Kali Linux VM | 192.168.192.x | Attacker machine for later projects |

All three VMs are on the same VMware NAT network. I manage the Wazuh server from my host over SSH.

## What I did

### 1. Installed the Wazuh server

I used the Wazuh install script (version 4.14.11) on Ubuntu Server:

```
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```

After it finished I opened the dashboard at `https://192.168.192.128` and changed the admin password with `wazuh-passwords-tool.sh`.

![Wazuh install finished](screenshots/01-wazuh-install-summary.png)

### 2. Installed the agent on Windows

```
msiexec.exe /i wazuh-agent.msi /q WAZUH_MANAGER="192.168.192.128" WAZUH_AGENT_NAME="Win10-Lab"
NET START WazuhSvc
```

At first the agent showed as Pending. After restarting the service it changed to Active.

![Agent active](screenshots/02-agent-active.png)

### 3. Sent Sysmon logs to Wazuh

Sysmon was already installed from Project 2 (SwiftOnSecurity config). The agent only sends basic Windows logs by default, so I added the Sysmon channel to the agent's `ossec.conf`:

```xml
<ossec_config>
  <localfile>
    <location>Microsoft-Windows-Sysmon/Operational</location>
    <log_format>eventchannel</log_format>
  </localfile>
</ossec_config>
```

Then I restarted the agent with `Restart-Service WazuhSvc`.

## Testing the detections

### Test 1: discovery commands

Attackers usually run these first to learn about a machine. I ran them in CMD:

```
whoami /all
net user
ipconfig /all
systeminfo
```

Wazuh fired rule 92031, "Discovery activity executed".

![Discovery alerts](screenshots/04-discovery-alerts.jpg)

When I opened one alert I could see the full story. I typed `net user`, which started `net1.exe` as a child process. Sysmon logged it as Event ID 1 (process creation) and Wazuh mapped it to MITRE ATT&CK T1087 (Account Discovery).

![Command line in the alert](screenshots/05a-discovery-details-command.jpg)

![MITRE mapping](screenshots/05b-discovery-details-mitre.jpg)

My verdict: a normal user ran a real Microsoft program from CMD, with Medium integrity (not admin). The file name, company and hash all point to the real Windows `net1.exe`. Low severity and expected in my lab. In a real company I would check if this user normally runs these commands.

### Test 2: failed logon

I tried to log in with an account that doesn't exist, a few times with a wrong password:

```
runas /user:fakeuser cmd
```

Nothing showed up at first (see problems below). After fixing the audit policy, Wazuh fired rule 60122, "Logon Failure - Unknown user or bad password", level 5.

![Failed logon alerts](screenshots/07a-failed-logon-alerts.jpg)

The alert shows Windows Event ID 4625, target user `fakeuser`, and SubStatus `0xc0000064`, which means the username doesn't exist. That matches the SubStatus table I made in Project 2.

![Failed logon details](screenshots/07b-failed-logon-details.png)

## Problems I ran into

- Disk full during install. The dashboard install kept failing and rolling everything back. The log said the disk was full. Ubuntu had only used half of the 48 GB disk, so I extended it with `lvextend` and `resize2fs`, cleaned up, and reinstalled.
- Old processes holding ports. After a failed install, old Wazuh processes were still using ports 1515 and 55000. I had to kill them and reboot before the install worked.
- Wrong IPs on the VMs. My Windows and Kali VMs had old static IPs (both `172.17.1.10`), so they couldn't reach the Wazuh server. I switched them to DHCP.
- Old TLS on Windows. PowerShell on this Windows build couldn't download files until I turned on TLS 1.2.
- Failed logons not showing. This was the biggest lesson. `auditpol` showed Logon auditing was set to Success only, so Windows never logged failed logons and Wazuh had nothing to see. I fixed it with:

  ```
  auditpol /set /subcategory:"Logon" /success:enable /failure:enable
  auditpol /set /subcategory:"Credential Validation" /success:enable /failure:enable
  ```

  A SIEM can only alert on logs it gets. If the audit policy is wrong, it's blind.

## What I learned

- How a Wazuh alert is built: the raw event, the rule that matched, the level, and the MITRE mapping.
- How to read an alert like an analyst: parent and child process, user, integrity level, hash, and time.
- The Events view only shows alerts, not every log. Normal activity like opening Notepad is level 0, so it doesn't show up unless you write a custom rule.
- Always check the logging on the endpoint first when an alert doesn't show up.

## Status

- [x] Wazuh server installed
- [x] Windows agent connected and active
- [x] Sysmon logs forwarded to Wazuh
- [x] Discovery alert tested (T1087)
- [x] Failed logon alert tested (4625)

**Next project:** AI-assisted alert triage, using the alerts from this lab.
