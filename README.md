# Higher Education Threat Intelligence Assessment

**Author:** Thomson Chilomo

## Overview

I analysed four publicly reported cybersecurity incidents involving Harvard University, Columbia University, Mount Royal University and Instructure Canvas. For each case, I documented what happened, the reported impact, what remained unknown and which controls could reduce the risk. The assessment includes a 90-day action plan for university IT teams.

## Key findings

- Verify unexpected requests through a trusted channel to reduce the risk of phone phishing.
- Test backup recovery and retain access logs so investigators can determine which files were accessed or copied.
- Prepare an alternative way to accept assignments if the learning platform goes offline.

## Practical lab

I used Nmap on a Kali Linux VM to scan its loopback address (`127.0.0.1`). The baseline scan found all 1,000 tested TCP ports closed. A targeted scan found TCP port 8000 open while a temporary Python web server was running. After I stopped the server, a follow-up scan confirmed that the same port was closed.

## Project files

- [Assessment report and 90-day action plan](Higher_Education_Threat_Intelligence_Assessment_With_Lab.docx)
- [Incident tracker and lab evidence summary](Incident_Tracker_Formatted.xlsx)
- [Baseline Nmap scan](kali-localhost-scan.txt)
- [Port 8000 open](kali-port-8000-scan.txt)
- [Port 8000 closed after shutdown](kali-port-8000-after-stop.txt)
