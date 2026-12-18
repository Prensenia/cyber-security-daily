# Next.js middleware bypass: one HTTP header can skip the login check

Date: 2026-12-18

On 16 December 2026, CISA added CVE-2025-29927 to its Known Exploited Vulnerabilities catalog. The bug is in Next.js, a popular React framework. It was found and fixed in March 2025. Now attackers are using it against apps that were never updated.

## What the bug is

Next.js apps can use a "middleware" function that runs before a page loads. Many apps use it to check if a visitor is logged in and to block private routes.

Next.js itself sends an internal HTTP header, `x-middleware-subrequest`, to mark that middleware has already run. This stops infinite loops. The server did not check that this header came from Next.js itself.

An attacker can add the same header to a normal request. Next.js sees the header and skips the middleware. If the middleware was the only login check, the visitor gets the protected page.

## Who is affected

Self-hosted Next.js apps (`next start` or `output: standalone`) on these versions:

- 11.1.4 up to 12.3.5
- 13.0.0 up to 13.5.9
- 14.0.0 up to 14.2.25
- 15.0.0 up to 15.2.3

There is no fix for 11.x.

Apps hosted on Vercel were not affected, because Vercel runs routing separately. Netlify and Cloudflare Workers were not affected for the same reason. Static exports do not run middleware.

## Why it matters now

- 21 March 2025: bug published, fixed versions released, CVSS score 9.1.
- 16 December 2026: CISA added it to the Known Exploited Vulnerabilities catalog, meaning there is evidence of active attacks. US federal agencies had until 19 December 2026 to fix it.
- The fix has been out for 21 months. The apps still exposed are mostly old side projects, client sites and internal tools nobody upgraded.

## What to do

1. Check your Next.js version. Upgrade to 12.3.5, 13.5.9, 14.2.25 or 15.2.3 or later.
2. If you cannot upgrade yet, strip the `x-middleware-subrequest` header at your web server or proxy.
3. Check login and permission inside the page or API route itself, next to the data. Middleware should be an extra layer, never the only lock.

## The takeaway

A lock that trusts a label on the door is not a lock. Put the permission check next to the data, and update old projects even when they look finished.

## Sources

- GitHub advisory GHSA-f82v-jwr5-mffw, 21 Mar 2025
- Vercel postmortem on the Next.js middleware bypass, 25 Mar 2025
- CISA alert adding 22 vulnerabilities to KEV, 16 Dec 2026
- CISA KEV catalog entry for CVE-2025-29927
- Datadog Security Labs analysis, 28 Mar 2025
- NCSC UK advisory, 28 Mar 2025
