# TryHackMe Labs

This directory contains documentation, write-ups, and notes for TryHackMe rooms and challenges that I've completed. Each lab is organized in its own subdirectory for easy reference.

## Structure

- Each lab has its own folder named after the room (e.g., `basic-pentesting/`)
- Inside each lab folder:
  - `README.md`: Detailed write-up of the lab, including objectives, methodology, steps, and key takeaways (flags redacted for public sharing)
  - `flags.txt`: Captured flags or credentials (automatically ignored by .gitignore for privacy)
  - `notes.txt`: Quick notes, commands, or reminders
  - `scripts/`: Any custom scripts or tools used during the lab
  - `screenshots/`: Images captured during the process (if applicable)

## Completed Labs

- [Offensive Security](offensive-security/) - Introduction to offensive security concepts and basic web exploitation
- [Defensive Security](defensive-security/) - Basics of defensive security, monitoring, and incident response
- [Being a Security Analyst](being-a-security-analyst/) - SOC analyst alert review, escalation, and firewall containment

## Lab Template

To document a new lab, copy the `lab_template.md` file into a new directory and fill it out.

## Getting Started

1. Create a new directory for the lab: `mkdir lab-name`
2. Copy the template: `cp lab_template.md lab-name/README.md`
3. Document your findings as you work through the room
4. Commit changes to track progress

## Tips

- Always document your thought process and commands used
- Include explanations for why certain techniques were chosen
- Note any challenges faced and how they were overcome
- Respect the platform's rules and don't share solutions publicly if they violate terms
- For public GitHub repos, avoid posting exact exploit paths, account values, or flags; keep notes as a learning journal instead of an answer key