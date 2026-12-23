# iPhone backup zero-day: CVE-2026-145459 (Day 08)

Date: 23 December 2026
Series: 100 Days of Understanding Cyber Security, Day 08

## The flaw

- CVE-2026-145459, iOS and iPadOS, component: MobileBackup.
- Class: SQL injection. A malicious SQLite database processed during a backup can lead to arbitrary code execution.
- CVSS 7.0 (high), per CISA's KEV row.
- Fixed in iOS 27.3.1 and iPadOS 27.3.1.

## Exploitation

- Apple: "aware of a report that this issue may have been exploited in an extremely sophisticated attack against specific targeted individuals on versions of iOS before iOS 27.3".
- Credited to Maddie Stone (OpenAI) and Bill Marczak (Citizen Lab, University of Toronto Munk School).
- No confirmed spyware link. Both researchers were credited in 2023 for iOS zero-days linked to an attempt to deliver commercial spyware.
- CISA added it to the KEV catalog on 22 December 2026, due date 25 December 2026.

## Same Apple batch

- 15 advisories released together.
- CVE-2026-114015: BoringSSL certificate validation issue; a privileged network attacker could intercept traffic.
- CVE-2026-145443: WebKit bug; a website could learn the user's IP address even with Private Relay enabled. Reported by Talal Haj Bakry and Tommy Mysk.
- Older iOS and iPadOS advisories from the same day do not list CVE-2026-145459 and do not say if those versions are affected.

## Second KEV entry, 22 December 2026

- CVE-2026-138442, ServiceNow AI Platform, CVSS 4.0 score 9.3, CWE-470 unsafe reflection.
- Unauthenticated remote user can bypass script sandbox restrictions and run arbitrary code on the instance.
- Disclosed 17 December 2026. ServiceNow's CVE record says it "detected limited exploitation of this vulnerability prior to remediation".
- ServiceNow's knowledge base article KB3241765 said the opposite in its first version; the CVE record and advisory text disagreed until the advisory was updated on 18 December. CISA's own enrichment lists exploitation as none, a third position. Treat exploitation claims as vendor-reported and disputed.
- Affected families: Yokohama, Zurich, Australia, Brazil, below the patch levels in KB3241765.
- CISA KEV due date 25 December 2026, forensic triage flag set.

## India note (22 December 2026)

- Delhi Police busted a pan-India fake CNG pump dealership racket. Key facilitator Rajat Biswas arrested from West Bengal.
- Method: fake websites, domain names, email IDs and misleading Google ads for Adani Total Gas dealerships.
- 16 cyber-fraud complaints across states, more than Rs 1 crore. One victim lost Rs 21,09,575.
- Source: ANI and The Hindu, 22 December 2026.

## Sources

- Apple security releases, 21 December 2026 (iOS 27.3.1, iPadOS 27.3.1).
- CISA KEV catalog, entries added 22 December 2026.
- CVE record CVE-2026-138442 (cve.org), ServiceNow KB3241765, The Hacker News 18 December 2026.
- Future Technology HQ patch guide, 22 December 2026 (credits, affected range).
- SecurityWeek and BleepingComputer coverage of the iOS zero-day.
- ANI, 22 December 2026; The Hindu, 22 December 2026.

## Caveats

- Apple gave no detail on the attack beyond one sentence. No attacker, no country, no victim count.
- CISA KEV date is 22 December; the Apple fix shipped the day before (Monday 21 December).
- Root cause detail (which folder restriction was added) comes from the patch guide, not from Apple's advisory text.
