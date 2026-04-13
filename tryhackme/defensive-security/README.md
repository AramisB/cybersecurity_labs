# Lab Title: Defensive Security

**Date Completed:** 2026-04-10  
**Difficulty:** Easy  
**Room Link:** https://tryhackme.com/room/defensivesecurity  
**Tags:** Defensive Security, Monitoring, Incident Response, Threat Detection

## Objective

This room introduces defensive security, focusing on protecting and securing systems rather than attacking them. You'll learn about the responsibilities of defenders, including detecting, investigating, and responding to attacks. Through a simulated monitoring dashboard, you'll help an apprentice analyst (Joe) identify suspicious activity, determine the nature of an attack, and take containment actions.

## Tools Used

- Monitoring Dashboard, SIEM (simulated)
- Virtual Machine environment

## Methodology

### Phase 1: Understanding Defensive Security

The room explains the core concepts of defensive security versus offensive security.

**Question:** What is the main goal of defensive security?  
**Answer:** Detect and respond to attacks

### Phase 2: Detect Suspicious Activity

Using the monitoring dashboard on the virtual machine:

1. Open the monitoring dashboard
2. Review recent alerts
3. Identify the suspicious source IP

**Question:** Which source IP address is generating the suspicious traffic?  
**Answer:** A suspicious source IP was identified in the alerts

### Phase 3: Identify the Attack

Investigate the attack details:

1. View the "URL Discovery Attempts" list
2. Examine the latest entry

**Question:** Copy the latest URL that the attacker has tried to find and paste it below.  
**Answer:** A URL discovery attempt targeting an admin-style page

### Phase 4: Stop the Attack (Containment)

Take immediate action to contain the threat:

1. Review completed security actions
2. Block the attacker’s source IP by adding it to the "Add Rule" textbox
3. Select "BLOCK" from the dropdown and press "Apply"

**Question:** When the success message appears, copy the flag and paste it below.  
**Answer:** FLAG REDACTED FOR PUBLIC SHARING

## Key Findings

- Suspicious traffic was traced to a single source IP address
- Attack Type: URL discovery attempts aimed at finding hidden admin-style pages
- Containment: Blocking the source stopped the attack, and the room confirmed successful mitigation

## Commands Used

[No terminal commands were used in this room; all actions were performed via the GUI monitoring dashboard.]

## Screenshots

[No screenshots provided; consider adding images of the dashboard if documenting further.]

## Lessons Learned

- Defensive security emphasizes monitoring, detection, and rapid response to threats
- Key steps in incident response: Detect → Investigate → Contain
- Tools like monitoring dashboards are crucial for real-time threat visibility
- Blocking malicious IPs is an effective immediate containment measure
- Understanding attacker behavior helps in identifying and mitigating threats early

## References

- TryHackMe Defensive Security Room
- General defensive security best practices