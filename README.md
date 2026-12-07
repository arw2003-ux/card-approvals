# Card Approvals

Approval queue for 2050 American Express charges.

- Hosting: Vercel, deployed from this repository (static `index.html`, no build step).
- Data: Supabase project `card-approvals` (tables `periods`, `lines`, `decisions`, `receipts`, `accounts`, `allowed_users`; private storage bucket `receipts`).
- Sign-in: email link. Only addresses in `allowed_users` can see or change anything (row level security).
- Amex lines are loaded by Claude from the Amex export. Approvals are posted to QuickBooks only after go-live is approved.
