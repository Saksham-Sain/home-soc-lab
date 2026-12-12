# Project 4: AI-assisted alert triage

**Date:** December 11, 2026

In this project I gave a pile of Wazuh alerts to an AI and asked it to sort the real threats from the noise. Then I checked its answers myself in Wazuh, one by one.

I wanted to see two things. Can AI save time on triage? And where does it get things wrong?

## Step 1: Make the alerts

I used my Windows VM from Project 3. I ran commands that look like an attack, plus some normal activity, in admin CMD:

```
:: discovery
whoami /all
net user
net localgroup administrators
systeminfo

:: failed logons (wrong password each time)
runas /user:administrator cmd
runas /user:fakeuser cmd

:: new user added to admins
net user labhacker P@ssw0rd123! /add
net localgroup administrators labhacker /add

:: persistence
schtasks /create /tn "LabUpdater" /tr "C:\Windows\System32\notepad.exe" /sc onlogon /f
reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\Run" /v LabTest /t REG_SZ /d "C:\Windows\System32\notepad.exe" /f

:: PowerShell (harmless, it only runs whoami)
powershell -NoProfile -ExecutionPolicy Bypass -EncodedCommand dwBoAG8AYQBtAGkA

:: normal noise
notepad
calc
ping 8.8.8.8

:: cleanup
net user labhacker /delete
```

## Step 2: Export the alerts

I exported the last 24 hours of alerts from Wazuh as a CSV. It had **1,031 alerts**. The file is here: [alerts-export.csv](alerts-export.csv).

![Raw alert queue](screenshots/01-raw-alert-queue.jpg)

The queue kept growing while I worked. It was at 1,400 when I took this screenshot.

## Step 3: The prompt

```
You are a SOC Tier 1 analyst. Below is a batch of Wazuh alerts from a Windows 10 lab machine.

For each alert group:
1. Label it: TRUE POSITIVE (suspicious) or NOISE (normal activity)
2. Give a priority: High, Medium, or Low
3. Explain why in one sentence
4. Name the MITRE ATT&CK technique if there is one

Then give me:
- A top 5 list of what an analyst should look at first
- Any alerts that look connected (same user, same time) and could be one attack

Only use what's in the data. If you are not sure, say "needs review".
```

I used Claude. The AI had already seen a quick summary of the file earlier in the same chat, so this was not a fully blind test.

## Step 4: What the AI said

The AI grouped the 1,031 alerts into about 20 groups. Its top 5:

1. Administrators group changed (level 12)
2. New user account created
3. Run key persistence and a "Base64" registry value
4. PowerShell dropped an exe in the temp folder
5. A burst of 374 "executable dropped" alerts at 20:29

It also built this attack chain on Win10-Lab:

| Time | Alert |
|---|---|
| 22:54 | Audit policy changed |
| 22:54 | Discovery commands |
| 22:55 | 3 failed logons |
| 22:55 | New account created and added to Administrators |
| 22:57 | Run key persistence |
| 22:58 | PowerShell dropped an executable |
| 22:59 | Account deleted |

## Step 5: Checking the AI myself

I opened each alert in Wazuh and looked at the fields: user, parent process, command line, file name and logon ID. Here is what I found.

### 1. Discovery alerts: half were not me

The AI marked all 16 discovery alerts as suspicious. I opened one from 22:54 and one from 22:47.

The 22:54 alert was mine. The parent was `net localgroup administrators`, the integrity level was High and the logon ID was `0x5ff63`, which is my session.

![Discovery by me](screenshots/02a-discovery-by-me.jpg)

The 22:47 alert ran with **System** integrity and logon ID `0x3e7`, which is the SYSTEM account. It came about a minute after the Wazuh agent started, so it was the agent's own scan.

![Discovery by system](screenshots/02b-discovery-by-system.jpg)

**AI was wrong.** About half of the discovery alerts were the system, not an attacker.

### 2. Audit policy change: it was my setup

The AI put "audit policy changed" as step 1 of the attack. The alert says **Success added** for **Process Creation**. That means logging was turned on, not off.

![Audit policy success added](screenshots/03a-audit-policy-success-added.jpg)

It was done by my account, `SS323-PC0`, in the same session `0x5ff63`, at the time I ran `auditpol`.

![Audit policy by my account](screenshots/03b-audit-policy-by-my-account.jpg)

**AI was wrong.** This was admin setup, not an attacker hiding their tracks.

### 3. The "Base64" registry value: false positive

Wazuh rule 92041 said a value with a Base64-like pattern was added to the registry, and the AI repeated that. The command line shows the real value was a normal path: `C:\Windows\System32\notepad.exe`.

![Registry false positive](screenshots/04-registry-base64-false-positive.jpg)

**AI was wrong.** Nothing was encoded. The Run key change itself is still real persistence (T1547.001).

### 4. PowerShell "executable" in temp: false positive

The AI put this in its top 5. The file was `powershell.exe.log` in `CLR_v4.0\UsageLogs`. It's a log file that .NET writes on its own. Wazuh saw `.exe` in the name and treated it like an executable.

![PowerShell log false positive](screenshots/05-powershell-log-false-positive.jpg)

**AI was wrong.** This is normal Windows behavior.

### 5. The level-15 alerts: Windows Disk Cleanup

Level 15 is the highest level. The timeline shows two big bursts, at 20:29 and at 23:06.

![Level 15 timeline](screenshots/06a-level15-timeline.jpg)

When I filtered by the program that made them, **240 of the 245** came from `cleanmgr.exe`, which is Windows Disk Cleanup. It copies DLL files into a temp folder every time it runs.

![Level 15 is Disk Cleanup](screenshots/06b-level15-is-disk-cleanup.jpg)

That leaves 5. Four of them were at 22:58, during my test. I opened one: PowerShell created a random `.ps1` file in the temp folder, which PowerShell does when it starts. I didn't open the other three or the one at 20:29.

![Other level 15 alerts](screenshots/06c-level15-other-5-powershell-temp.jpg)

**AI was partly right.** It didn't trust the burst just because of the high level, which was correct. But it got the count wrong and missed the 4 alerts in my test window.

### 6. Account deleted: it was my cleanup

The AI called the deletion "attacker cleanup". The alert shows `labhacker` was deleted by `SS323-PC0`, in the same session `0x5ff63` as everything else I did.

![Account deleted](screenshots/07-account-deleted.jpg)

**AI was wrong here,** but in a real company you can't know who is behind an account from the alerts alone. An unexpected deletion still needs checking.

## Results

| Check | AI said | Real answer | AI right? |
|---|---|---|---|
| Discovery | All suspicious | Half were the Wazuh agent (SYSTEM) | No |
| Audit policy | Attack step 1 | My setup, logging turned on | No |
| Registry value | Encoded data | Plain notepad.exe path | No |
| PowerShell temp file | Possible payload, top 5 | .NET log file | No |
| Level-15 burst | Probably an install | Windows Disk Cleanup | Mostly |
| Account deleted | Attacker cleanup | My cleanup | No |
| Main attack chain | Failed logons, new admin user, Run key | Yes, that's what I did | Yes |

## Detection gap

My scheduled task (`schtasks /create`) did not create any alert. That's a common persistence method, and Wazuh missed it with the default rules. The AI couldn't report it either, because you can't see a missing alert in the data. I only knew because I ran the command.

## What I learned

- AI was fast at grouping 1,031 alerts and building a timeline. That part would save real time.
- AI trusts rule names. If a rule says "Base64" or "executable", the AI repeats it without checking.
- AI couldn't tell a person from the system. Checking the user, integrity level and logon ID fixed that every time.
- The logon ID was the most useful field. The same `0x5ff63` showed up on almost every alert I caused.
- The highest-level alerts were noise. Sorting by level alone would have sent me to Disk Cleanup first.
- The CSV export only has 5 columns. Next time I'll export JSON so the AI gets the user, command line and file name too.

## Status

- [x] Generated test alerts on the Windows VM
- [x] Exported 1,031 alerts from Wazuh
- [x] Wrote the triage prompt and ran it
- [x] Checked 6 AI decisions against the raw alerts
- [x] Found one detection gap (scheduled task)

**Next project:** brute-force detection.
