# Card Approvals

Approval queue for SKYLAKE's 2050 American Express charges. Rules live in `AP Rules.md` in the
4. Invoicing + Expenses folder; this file only covers the site.

- Hosting: Vercel, deployed from this repository (static `index.html`, no build step).
- Data: Supabase project `card-approvals` (tables `periods`, `lines`, `decisions`, `receipts`, `imports`, `accounts`,
  `allowed_users`; private storage bucket `receipts`). Never the `skylake-receipts` project (Receipt Desk).
- Sign-in: email and PIN. Users are created in Supabase (Authentication > Users, Auto Confirm) and listed in
  `allowed_users`. Row level security limits everything to those users.
- Amex activity: Reconcile > Import Amex file (Excel export preferred). Duplicates, pending rows and anything before
  12/01/2026 are skipped.
- Receipts: Scan receipt (photo or file, optional Dept and description). Photos are read in the browser and matched to a
  charge: 85% sure or more attaches, less is a suggestion.
- Claude's scheduled run (weekdays about 9, 12, 4 Eastern) files stamped receipts to SharePoint, processes the Receipt
  and Invoice inboxes, and posts approved charges to QuickBooks once `December live` is YES in AP Rules.
- Edge function `receipt-relay` lets the run fetch receipt files (key in `relay_config`, service role only).
