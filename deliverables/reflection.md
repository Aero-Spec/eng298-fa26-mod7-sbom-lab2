# Module 7 – Maintaining Secure Systems with SBOMs and Patching

**Anshrin Srivastava | ENG 298**

## Baseline and Post-Update Results

My Codespace ran Debian 12 (Bookworm). Syft detected 1,891 packages both before and after patching.

| Severity | Before | After |
|---|---:|---:|
| Critical | 62 | 57 |
| High | 456 | 418 |
| Medium | 551 | 525 |
| Low | 124 | 117 |
| Negligible | 911 | 911 |
| Unknown | 45 | 45 |
| Total | 2,149 | 2,073 |

Based on the saved vulnerability reports, patching reduced the number of findings by 76, or approximately 3.54%.

## CVE Analysis

One vulnerability I found during my initial scan was CVE-2023-45853, which was classified as critical by Grype. After looking it up in the NVD database, I learned that MiniZip can experience an integer overflow when handling excessively long filenames, comments, or extra fields, potentially causing a heap buffer overflow.

Source: https://nvd.nist.gov/vuln/detail/CVE-2023-45853

## System Updates

There were 23 available package updates. Three examples are shown below.

| Package | Previous Version | Updated Version |
|---|---|---|
| apt | 2.6.1 | 2.6.2 |
| libc6 | 2.36-9+deb12u14 | 2.36-9+deb12u15 |
| libpam0g | 1.5.2-6+deb12u2 | 1.5.2-6+deb12u3 |

I installed the updates using sudo apt upgrade -y and checked for any remaining updates. No additional upgrades were listed, and the package comparison file showed the changes in package versions.

## Reflection Questions

1. What would complete mediation require when a process tries to open a protected file? How could patching help preserve that protection?

The operating system should check whether a process has permission to access a file every time it attempts to open it. Patching helps prevent processes from exploiting known vulnerabilities to bypass these permission checks.

2. Why is generating a new SBOM after patching essential to assurance?

Just because an update was installed does not necessarily mean that every vulnerability was resolved. Generating another SBOM allows us to check which versions are actually installed and determine whether the updates made a difference.

3. What risks persist when organizations delay system updates?

When organizations delay updates, they leave their systems exposed to vulnerabilities that attackers may already know how to exploit. This can lead to unauthorized access, data breaches, or disruptions that could have potentially been prevented through regular maintenance.

4. How does this exercise embody the secure design lifecycle principle?

This exercise showed me that securing a system does not end once it has been designed and deployed. Even after installing all available updates, my scan still showed remaining vulnerabilities, which demonstrates why continuous monitoring, patching, and verification are necessary.