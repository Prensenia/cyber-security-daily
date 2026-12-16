# Hash chains make tampering visible

Date: 2026-12-16

If you keep an audit log, you want to know when someone changes an old row. A hash chain does that with almost no effort.

## How it works

1. Pick a hash function. SHA-256 is fine.
2. Each new log row stores a hash of the row before it.
3. Row 1 hashes row 0. Row 2 hashes row 1. And so on.

If someone edits row 5, the hash stored in row 6 no longer matches row 5. When your check runs, it stops at row 5 and says the chain broke there.

## Why it is useful

- Silent edits become noisy. You can point to the exact row.
- New rows cannot hide a gap. A missing row breaks the next match.
- Checking is cheap. You recompute the hashes and compare.

## Its limit

A hash chain alone cannot stop someone who deletes the tail of the log. Store the latest hash somewhere separate. Print it in a report, sign it, or write it to a second system. If the tail is tampered with, the stored hash will not match.

This is why evidence tools keep a hash chain plus an outside anchor. The chain shows where the change is. The anchor shows that the log once ended at a known state.
