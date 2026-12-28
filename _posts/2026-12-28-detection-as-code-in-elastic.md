---
title: "Detection-as-Code in Elastic"
summary: "Detection rules managed like software: stored in Git, checked automatically and deployed to Elastic through its API."
tech: [Elastic, Python, Git, GitHub Actions, MITRE ATT&CK]
date: 2026-12-28
description: "How I built a detection-as-code pipeline for Elastic by following TCM Security's Detection Engineering for Beginners course."
---
Detection rules are easier to trust when they're treated like code. In this project, every rule lives in Git, gets checked automatically before it reaches the SIEM, and has a history of who changed what and why.

I built this by following TCM Security's *Detection Engineering for Beginners* course. The detections and scripts were written by the course instructor, Anthony Isherwood ([original repository](https://github.com/isherwood-sec/detection-engineering)). I set it up in my own lab, adapted the scripts and workflows, and documented how to run it.

## How it works

1. **Write the rule** as a TOML file, including its query, severity and MITRE ATT&CK mapping.
2. **Check it automatically.** On every push, GitHub Actions runs two Python checks:
   - `validation.py` confirms each rule has the fields its rule type needs.
   - `mitre.py` checks each ATT&CK technique ID against MITRE's published data.
3. **Deploy it to Elastic.** Python scripts send rules to Kibana's detection rules API, either every rule or only the ones that changed. New rules are created and existing ones are updated.
4. **Report on coverage.** Metrics scripts turn the rules into a monthly report, a CSV export and an ATT&CK Navigator layer.

API keys and the Kibana address come from environment variables and GitHub secrets, never from the code.

## The detections

These detections come from the course.

| Detection | ATT&CK |
|---|---|
| PowerShell execution via a BAT file | T1059.001 |
| PowerShell Invoke-WebRequest downloading a .bat file | T1059.001 |
| Potential Metasploit (msfvenom) PowerShell payload | T1059.001 |
| .bat files in HTTP traffic on an unusual port | T1059.003 |
| Suspicious file added to a registry autorun key | T1547.001 |
| Suspicious file written to the Windows Temp folder | T1082, T1217 |
| Data archived in the Windows Temp folder | T1074.001 |
| Zip files sent over FTP | T1020 |
| Nmap and Nikto user agents | T1046 |
| More than 1,000 requests to a web server in 5 minutes | T1046 |

The rules run against data from my home lab, including Sysmon and Zeek logs.

## What I learned

**Working with Elastic's API.** I learned how to use Elastic's API not only to push new detection rules, but to update existing ones as well.

**Automating detections.** I really enjoyed writing code to automate detection rules. Syncing rules to Elastic from Git made keeping them up to date much easier.

**Seeing attacks in the logs.** Running each attack path and then looking at the activity it left behind was amazing. I could see exactly how each attack happened, then write specific rules to catch it next time. Creating and testing those rules was a lot of fun.

**Git and GitHub Actions.** I learned how to use Git to manage the rules, and how to use GitHub Actions to check them automatically.

## What's next

I'm now taking TCM Security's Practical Ethical Hacking course. Seeing attacks from the attacker's side will help me write better detections for them.

I'm also building a similar edition for Splunk, so I can track detection rules in Git and push them to Splunk the same way.
