# Work Desk — notes for Claude Code

Work Desk is Garg Shekhar & Company's client-request desk: client mail becomes tickets, documents go on to FinCom.
Live at https://caanshulgarg.github.io/work-desk/ (GitHub Pages, branch `main`, single file `index.html`).

## Pieces
- **Front end:** `index.html` — plain HTML/CSS/JS, supabase-js v2 from jsDelivr. No build step. Push to `main` = live.
- **Database:** Supabase project `office-automation` (`nammtjodwylgvdobmdrs`, Mumbai). RLS on every table:
  partners see all; managers/staff see only clients assigned to them (`client_visible()`, `is_partner()`).
- **Mail checker (Collector + Poster):** a claude.ai scheduled task, hourly 7:30 am–9:30 pm IST, Mon–Sat.
  Reads the Gmail inbox `anshul@fincomindia.in` (ap.anshulgarg@gmail.com forwards into it), calls
  `agent_ingest_message()`, `request_attachment_fetch()`, `run_classifier()`, `run_poster()`.
- **FinCom link:** `run_poster` posts documents into FinCom's Supabase (`tds-desk`, `nrtczucrlgalvtojwoes`)
  as `records` rows with `kind='inbox'` — the only thing ever written there.
- **Edge functions** (office-automation): `fetch-gmail-attachments` (takes `ticket_id`, optional `message_id`), poster, classifier.

## Key database functions
- `agent_ingest_message(...)` — dedupes by `external_id` and by Message-ID (`p_message_key`), adds replies in an
  open thread (`p_thread_key` = Gmail threadId) to the existing ticket as a follow-up. service_role only.
- `agent_match_sender(email)` — exact email → phone → client's company domain (one client only; never public mail
  domains, see `public_mail_domains()`, or the firm's own).
- `tickets_guard` trigger — GST/ITR/TDS/ROC/audit/certificate/books tickets cannot be filed/closed without evidence (ARN/UDIN/SRN).

## Owner's standing rules
- Emails: drafts only, never send. Never delete any file, email, ticket or row.
- Ask when unsure. Test changes before pushing live; DB tests in a transaction that is rolled back.

## State (21 Dec 2026)
- Redesigned UI; added: Team page, add/edit/import clients (paste from Excel), client profile, WhatsApp reply,
  due dates add/done, queue export, mail-checker status bar.
- Only 3 active clients so far — the real client list still has to be imported, staff added on the Team page.
- Open question: does anshulggrg@gmail.com forward into anshul@fincomindia.in? Not seen yet.
- Being considered: merging Work Desk into FinCom (see conversation of 21 Dec 2026).
