# Lab Title: Being a Security Analyst

**Date Completed:** 2026-04-13  
**Difficulty:** Easy  
**Room Link:** https://tryhackme.com/room/beingasecurityanalyst  
**Tags:** Defensive Security, SOC Analyst, SIEM, Incident Response

## Objective

This lab simulates the daily role of a security analyst in a Security Operations Center (SOC). You learn to monitor alerts, identify malicious activity, escalate incidents, and take containment actions such as blocking malicious IP addresses.

## Tools Used

- Simulated alert dashboard
- SIEM dashboard
- Firewall blocking interface

## Methodology

### Phase 1: Alert Review

Open the lab and navigate to the alert dashboard.

**Question:** What was the malicious IP address in the alerts?  
**Answer:** The alert dashboard identified a malicious IP address in the critical alerts.

**Question:** To whom did you escalate the alert with the malicious IP?  
**Answer:** The alert was escalated to the appropriate analyst or team contact shown in the lab interface.

### Phase 2: Containment

Block the malicious IP address on the firewall.

**Question:** What message did you get after blocking the IP address on the firewall?  
**Answer:** THM{until-we-meet-again}

### Phase 3: SIEM Investigation

Inspect the SIEM dashboard and identify the malicious IP from the critical alerts. Then switch to the IP Hunter tab for further investigation.

**Observation:** The SIEM dashboard provides the necessary context to track threat activity and confirm the malicious source.

## Key Findings

- Security analyst work is focused on rapid detection, escalation, and containment of threats
- Critical alerts often require escalation to a specialized team or senior analyst
- Firewall blocking is used as an immediate containment action for malicious IPs

## Lessons Learned

- A SOC analyst must stay organized under pressure and prioritize alerts effectively
- SIEM dashboards are essential for spotting suspicious activity and tracking incidents
- Escalation and collaboration are key parts of the defensive workflow

## References

- TryHackMe Being a Security Analyst Room
- SOC analyst best practices
