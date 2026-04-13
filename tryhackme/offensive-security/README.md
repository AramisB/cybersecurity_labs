# Lab Title: Offensive Security

**Date Completed:** 2026-04-10  
**Difficulty:** Easy  
**Room Link:** https://tryhackme.com/room/offensivesecurity  
**Tags:** Web Exploitation, Directory Busting, Hidden Pages

## Objective

This introductory room teaches the basics of offensive security by simulating a hacker's actions to find system vulnerabilities. You'll hack your first website in a safe and legal environment to understand how ethical hackers operate, specifically targeting a fake banking application called FakeBank.

## Tools Used

- Dirb (directory busting tool)
- Web browser
- Terminal

## Methodology

### Phase 1: Reconnaissance

The room introduces the concept of offensive security and explains the difference between offensive and defensive security.

**Question:** Which term describes simulating a hacker's actions to find system vulnerabilities?  
**Answer:** Offensive Security

### Phase 2: Initial Access and Observation

A virtual desktop simulates a real system. The FakeBank application launches in the browser.

**Question:** What is the bank account number shown in the FakeBank application?  
**Answer:** A target account number displayed in the app

### Phase 3: Vulnerability Discovery

Using the terminal, we employ dirb to discover hidden pages on the website.

Command used:
```
dirb http://fakebank.thm
```

The tool discovered a hidden admin-style page on the site.

### Phase 4: Exploitation

Navigate to the hidden admin panel by appending the discovered path to the website URL.

In the panel:
- Select the target account
- Deposit funds into the account
- Click "Deposit Money"

This action triggers a flag popup.

**Question:** [Flag obtained from the popup]  
**Answer:** FLAG REDACTED FOR PUBLIC SHARING

## Key Findings

- Hidden pages can be discovered using directory busting tools like dirb
- A hidden admin-style endpoint allowed unauthorized account changes, demonstrating a critical vulnerability
- The lab shows the importance of protecting hidden or unlinked web resources

## Commands Used

```bash
# Directory busting
dirb http://fakebank.thm
```

## Screenshots

[No screenshots provided in the walkthrough; add if available]

## Lessons Learned

- Offensive security involves proactively identifying vulnerabilities before malicious actors can exploit them
- Tools like dirb are essential for discovering hidden web directories
- Always test for common web vulnerabilities such as exposed admin panels
- Ethical hacking requires operating within legal boundaries

## References

- TryHackMe Offensive Security Room
- Dirb documentation: https://tools.kali.org/web-applications/dirb