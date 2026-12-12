# Write Club

**Live:** [writeklub.com](https://writeklub.com)

A live platform where screenwriters upload scripts, review each other in judged bouts and tournaments, earn vouchers, and climb a public leaderboard.

## Challenge

Writers rarely get honest, on-time feedback. The platform had to make reviewing fair and worth finishing, match scripts by format and genre, keep every PDF private to the right people, stop low-effort or machine-written reviews, and run an internal currency with no payment processing.

## Key Features

- **Competition engine:** Bouts of four and knockout tournaments of eight, scored by W-L, average score out of 5, and points.
- **Fair-play rules in the data model:** Anonymous reviews, 10-day deadline, 100-word minimum, flags, and auto-suspension.
- **Closed-loop voucher ledger:** PostgreSQL-backed internal currency with entry prices by format and refunds on cancelled contests.
- **Private script storage:** Script PDFs in S3-compatible storage with permissioned downloads and per-script visibility.
- **Platform UX:** Format and genre leaderboard, bout table and community votes, and night mode.

## Stack

Next.js, React, Node.js, PostgreSQL, S3-compatible storage, Role-based access













