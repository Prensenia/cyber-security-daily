# Bank of Maharashtra: ₹92.54 crore left while the OTP system was broken

**Day 05 · 100 Days of Understanding Cyber Security · 20 Dec 2026**

Police in Pune said on 19 December that cyber criminals moved ₹92 crore out of Bank of Maharashtra by exploiting the bank's online banking system. The money was taken from corporate accounts, including accounts of the BCCI and the Chief Minister Gram Sadak Yojana. The Hindu reported this.

The transfers happened between 14 and 17 December. The entry point was the bank's corporate payment portal, MahaPay. Police said the one-time password (OTP) system was compromised. An FIR was registered on 19 December.

The bank told the stock exchanges on 19 December that it had taken steps, that it expects no material impact on operations, and that a detailed assessment is under way. The bank did not share the nature of the incident, the systems involved, or the data scope.

## Why this matters

This is a corporate payment system, not a customer who shared a code with a caller. When the second factor is weak on the server side, the six digit code protects nothing.

Three things stand out:

1. **OTP is one check, not safety.** If the server accepts a code too loosely, or a session can be reused, the code adds little.
2. **Approval logic is the real lock.** Corporate portals move large sums. Beneficiary changes, limits and approvals must be checked on their own.
3. **Detection delay is expensive.** Three days passed between the first transfer and action.

## What institutions should add

- Bind a session or a device to each payment approval.
- Sign the transaction, not just the login.
- Check amount and velocity limits on the server for every transfer.
- Send an out-of-band confirmation for a new beneficiary.
- Alert on the first unusual transfer, not after a pattern is clear.

## If you use a bank portal

- Read the transaction alert. Do not skip it.
- Check beneficiary limits on your account.
- Report an unexpected debit the same day.

## Note on facts

The amount and mechanism come from police statements. The bank has not confirmed details. The investigation is ongoing.

Sources: The Hindu (19 Dec 2026), Mathrubhumi English (20 Dec 2026), Bank of Maharashtra filing to BSE and NSE dated 19 Dec 2026 (ref AX1/ISD/STEX/98/2026-27), The Hindu BusinessLine (19 Dec 2026).

For education only. Do not test any system without permission.
