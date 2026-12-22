# The password inside the product

**Day 07 · 100 Days of Understanding Cyber Security · 22 Dec 2026**

Every piece of software that runs on a network needs to log in somewhere. Sometimes, instead of a login, the maker leaves a password inside the product. Anyone who learns that string is already inside.

That is the flaw at the centre of the worst enterprise security story of this week.

## What happened

Mitel sells MiCollab, a calling and meeting system used inside companies. On 2 December 2026, Mitel published advisory MISA-2026-0015 covering 15 vulnerabilities in MiCollab and in the MiVoice Business Solution Virtual Instance (MiVB SVI). Mitel confirmed that eight of the 15 are being exploited in real attacks.

On 18 December 2026, CISA added ten of them to its Known Exploited Vulnerabilities catalog, with a patch deadline of 21 December for US federal agencies. The same day, NHS England's cyber alert team published alert CC-4925 and said further exploitation is likely.

The eight confirmed exploited flaws:

| CVE | Component | Weakness | Score |
|---|---|---|---|
| CVE-2026-146868 | MiCollab Client Service | Arbitrary file upload, code runs as the web server | 9.9 |
| CVE-2026-146888 | AWV conferencing | Command injection, no login needed if you know a live meeting ID | 9.0 |
| CVE-2026-155112 | AWV conferencing | Command injection, logged in user | 8.8 |
| CVE-2026-155111 | AWV conferencing | Command injection through a misconfigured web server | 8.1 |
| CVE-2026-155117 | NuPoint messaging | Privilege escalation from a config file | 7.8 |
| CVE-2026-146859 | AWV conferencing | Command injection | 7.2 |
| CVE-2026-146857 | AWV conferencing | SQL injection, admin can run system commands | 7.2 |
| CVE-2026-146879 | AWV conferencing | Hard-coded service account credentials | 6.5 |

Scores are Mitel's own, CVSS v3.1.

## Why a 6.5 mattered

CVE-2026-146879 is the interesting one. The conferencing component shipped with embedded service account credentials. An attacker who knows that string can reach conferencing functions without logging in, create a meeting and schedule it.

Read that again with the next row in mind. To abuse CVE-2026-146888, the 9.0 command injection, the attacker needs an active conference ID. The 6.5 flaw hands it over.

So a medium-rated mistake in one component becomes the entry ticket for a critical one next door. Mitel says impact increases when the flaws are used together. That is why organisations should not triage by score alone.

## What attackers did after they got in

Security firm Lupovis published the toolkit it recovered from devices. Its first step was a Shodan search for exposed MiCollab servers, limited to Canada and Germany. It detected that toolkit on 27 November 2026, saw an upload probe on 4 December, and web shell upload attempts on 13 December.

In the conferencing component, the crew put commands into uploaded file names, used path traversal to write PHP web shells into the conference slides folder, and ran commands from there. The toolkit also carried tools for reading Veeam backup files, a Chisel reverse tunnel, and a list of known Windows domain attacks. The crew read stored credentials from the phone system, then tried employees' MiCollab passcodes as their Windows passwords.

A phone system became a route to the domain controller.

What is not known: Mitel and Lupovis have not said which CVE was used in which specific intrusion.

## The fix

Patch MiCollab to 10.3 HF1 or later. Patch MiVB SVI to R2.1.0.9-06 or later.

Do not stop at patching. CISA marks seven of the eight KEV entries for forensic triage, which means organisations should treat exposed systems as possibly compromised rather than simply updated. Keep conferencing interfaces off the public internet where you can.

## For people who write software

Hard-coded credentials are weakness number 798 in the common weakness list. The entry is old. The mistake keeps shipping.

A hard-coded password cannot be rotated by the customer. It survives every password policy. It sits in the binary, in the container image, in the backup, and in every copy of the firmware that was ever released. There is no incident response step that removes it, only a vendor patch.

Three habits that prevent it:

1. Secrets come from the environment or a secret store. Never from source, never from an image layer.
2. A scanner runs on every commit. gitleaks or trufflehog for repos, and image scanning in the build.
3. Service accounts get their own credentials per install, generated at first boot.

## Sources

- Mitel advisory MISA-2026-0015: https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0015
- CISA KEV additions, 18 Dec 2026: https://www.cisa.gov/news-events/alerts/2026/12/18/cisa-adds-10-known-exploited-vulnerabilities-catalog
- The Hacker News, 18 Dec 2026: https://thehackernews.com/2026/12/hackers-exploit-eight-mitel-micollab.html
- NHS England cyber alert CC-4925, 18 Dec 2026: https://digital.nhs.uk/cyber-alerts/2026/cc-4925
- CSA research note on the MiCollab chain: https://labs.cloudsecurityalliance.org/research/csa-research-note-mitel-micollab-mivb-svi-exploitation-20261/
- Field Effect, 21 Dec 2026: https://fieldeffect.com/blog/eight-additional-mitel-micollab-exploited
- CWE-798, use of hard-coded credentials: https://cwe.mitre.org/data/definitions/798.html

*For education. Do not test any system without written permission.*
