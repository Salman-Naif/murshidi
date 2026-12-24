# Database

This is the bot's **operational** database (users, approvals, logs) — not the knowledge base.
Knowledge documents live in whatever RAG system you connect (see the main README).

> All data in this folder is **fictional demo data**. Never commit real student data (national IDs, phones, Telegram IDs).

## 1. Google Sheets

**Quick setup:** Google Drive → Upload `murshidi-database-template.xlsx` → *Open with Google Sheets* → *File → Save as Google Sheets*. Copy the sheet ID from the URL into `GOOGLE_SHEET_ID`, then share the sheet with your service-account email (Editor).

Alternatively, create the tabs manually and import each CSV from `google-sheets/`.

| Tab | Purpose | Key |
|---|---|---|
| `UniversityData` | Official records used to verify a student at registration | `user_id` |
| `Users` | Registered bot users (students + supervisors) | `telegram_id`, `user_id` |
| `PendingApprovals` | AI answers waiting for supervisor review | `approval_id` |
| `ActivityLog` | Searches, generated answers, supervisor actions | — |
| `ErrorLog` | Workflow errors | — |
| `DailyStats` | Daily counters (reporting) | `date` |

### Relationships
```
UniversityData.user_id ──(verified at registration)──▶ Users.user_id
Users(student).supervisor_id ───────────────────────▶ Users(supervisor).user_id
Users.telegram_id ──▶ PendingApprovals.student_telegram_id / supervisor_telegram_id
```

### Column notes
- `phone`: `9665XXXXXXXX` (the bot also accepts `05XXXXXXXX` and treats both as the same number).
- `role`: `student` | `supervisor`.
- `status` (Users): `active`. `status` (PendingApprovals): `pending` → `approved` | `edited`.
- Supervisors must exist in **both** `UniversityData` and `Users` (with their `telegram_id`), and must press **Start** on the supervisor bot.
- Keep ID/phone columns as **Plain text** (Format → Number → Plain text) so leading zeros are kept.
