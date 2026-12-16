# OweKay

**Your debt. Under control.** A friendly personal debt tracker. The app logo and display name are configured in the app; existing project IDs, URL schemes and Supabase settings remain compatible.

A personal debt tracker for **money I owe**. Add a debt with the person or lender's name in the same form, then record repayments you make. The dashboard shows what you still owe, what you repaid this month, overdue debt and upcoming due dates.

Example: I owe a lender ₱1,000. I record a ₱250 repayment. My remaining debt is ₱750. All arithmetic happens in PostgreSQL using NUMERIC values.

The clean interface includes searchable selectors, calendar dates, a full-payment shortcut and a focused repayment flow. See [UI changes and validation](docs/UI-UX.md).

## Upgrade your existing Supabase project

The app now uses new personal ledger tables. Your existing Supabase URL, public key and email account still work. The original customer/collection test data remains in the old tables and is **not converted into your personal debts**.

1. Open Supabase → SQL Editor → New query.
2. Open [the personal debt migration](supabase/migrations/202611130003_personal_debt_tracker.sql), copy the entire file, and run it **once**. It uses a transaction so a failed run rolls back rather than leaving a partial migration.
3. Restart Expo using the commands below.
4. Sign in and create your personal tracker, for example `My debts`.
5. Run [migration 006](supabase/migrations/202611230006_inline_debt_person.sql) once to enable saving a new person and debt together. Then open Add debt, enter the name and amount, and save. Existing people can also be selected. See [one-step debt entry](docs/ONE-STEP-DEBTS.md).

You do not need to rerun migrations 001 or 002 on a project that already has them. No records or tables are deleted by the new migration. For a fresh project, migration 003 contains the personal ledger schema; the CLI can also apply all checked-in migrations in order.

## Run the app

```powershell
cd "C:\Users\harre\OneDrive\Documents\ChatGPT\UtangBuddy.AI"
npm ci
# Create .env from .env.example if you have not already configured it.
npm start -- --clear
```

The two public values in `.env` are:

```env
EXPO_PUBLIC_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=YOUR_PUBLIC_CLIENT_KEY
```

A public publishable key works in the `ANON_KEY` variable too. Keep this variable name unchanged. Private service-role and AI keys never belong in the app. Existing `.env` values do not need to change for this upgrade.

Scan the QR code in Expo Go using the same Wi-Fi as your computer. Press W for the web preview. [APK build instructions](docs/ANDROID-APK.md) explain the configured EAS `preview` build profile. Native device behavior and a signed APK still require separate validation.

## Supabase Auth

Enable email/password sign-in and email confirmation. Allow your actual Expo Go development URL, such as `exp://YOUR_LAN_IP:8081/--/**`, under Authentication → URL Configuration → Redirect URLs. Also add `utangbuddy://**` for the installed app and `http://localhost:8081/**` for local web testing. Use the port printed by Expo if it differs. Configure SMTP before onboarding other users; Supabase's default email service restricts recipients.

Confirm account emails on the same device/browser used to register. Sessions persist in native SecureStore, or browser localStorage. App routes remain protected while authentication and the personal profile load. Signed-in and signed-out route groups provide their own index screens, and Expo Go URL normalization handles QR launches. Sign-out uses the route guards without a competing startup redirect.

## Personal debt features

- Home: total money I owe, repayments I made this month, overdue debt, upcoming due dates and recent activity.
- Who I owe: search, edit and archive people and view each balance; add a debt directly from this list.
- Add money I owe: enter a new person's name inline or choose someone saved. Only name and amount are required; phone, note and due date are optional, and recorded date defaults to today.
- Repayments: full or partial repayments I made, method, date and optional reference. Overpayments are rejected in the database.
- Activity: debt additions and outgoing repayments, with filters. A debt adds to my liability; a repayment reduces it.
- Reports: monthly debt and repayment charts, 3/6/12-month views and current balances by lender. Run [reporting migration 005](supabase/migrations/202611200005_personal_debt_reports.sql) once; see the [Reports guide](docs/REPORTS.md).
- Reminders (Home → Next repayments → View all): my outstanding due dates, a repayment shortcut, and optional AI updates from me to my creditors.
- Settings: personal tracker name and opt-in upcoming due notifications, with 1, 3 or 7 days’ notice plus a due-day alert.

Amounts and dates are entered manually. The app does not import bank transactions or calculate interest automatically. Archiving a creditor keeps the debt/history and still permits repayments. Incorrect repayments can be reversed with a reason; both records remain auditable.

## Upcoming due notifications

The top-right bell opens an in-app inbox with unread badges, upcoming/overdue dues and app announcements, events, maintenance notices and release updates. Dues use the existing ledger. To enable the announcements feed, run [migration 004](supabase/migrations/202611170004_app_announcements.sql) once in Supabase SQL Editor. See [publishing and inbox setup](docs/NOTIFICATION-INBOX.md).

On your phone, open **Settings → Upcoming dues**, choose **1, 3 or 7 days**, tap **Turn on due notifications**, and allow the system permission. Alerts are scheduled at **9:00 AM Philippine time** before the debt’s due date and again on the due date. Use **Send test notification** to try a notification after about five seconds. Alerts contain no lender names or balances.

These are local device notifications; no extra SQL, push server, or paid service is required. Preferences are stored separately per account on each phone. Future alerts refresh automatically after ledger changes and when you return to the app; fully paid debts are removed. Sign-out cancels the app’s due alerts. The nearest 60 alerts are scheduled, grouped by date/type. Open the app to refresh after changes made on another device. Debts without due dates and alerts whose 9:00 AM time has already passed are skipped.

Scheduled alerts can be delivered while the app is closed, subject to the phone’s permissions, notification channel, battery restrictions and Do Not Disturb settings. Web notifications are not included. Local notifications can be tried in Expo Go; physical-device delivery and installed-app behavior still need validation. See [Expo notifications documentation](https://docs.expo.dev/versions/v58.0.0/sdk/notifications/).

## Optional borrower-facing AI updates

The personal app calls the new `draft-payment-update` function. The old `generate-reminder` function belongs to the superseded collections prototype and is not called by this app.

```powershell
supabase secrets set OPENAI_API_KEY=YOUR_PRIVATE_KEY OPENAI_MODEL=YOUR_ENABLED_TEXT_MODEL
supabase functions deploy draft-payment-update
```

If Edge secrets are already configured, they can be reused. The function validates the caller and reads `personal_ledger_snapshot` under their RLS permissions. It drafts a first-person message acknowledging money **I owe the recipient**, without making up repayment dates or promises. It never asks the recipient to pay me. The provider receives tone/language instructions without names, contact information or balances; the server inserts the exact database balance into its returned template. AI has no tools to alter money or records.

Review and edit the draft, confirm saving, then optionally copy it. Nothing is sent automatically. Due-date tracking and the core ledger work without AI configuration. The provider integration follows the [OpenAI text generation documentation](https://developers.openai.com/api/docs/guides/text) and has not been live-tested without the required account secrets.

## Data integrity and privacy

The new tables are `personal_books`, `personal_book_members`, `creditors`, `personal_debts`, `repayments`, `repayment_reversals`, `personal_payment_drafts` and `personal_draft_requests`. Each user owns one private personal book. RLS and composite foreign keys isolate all records. Clients cannot add themselves to someone else's book or edit financial rows directly.

`record_borrowing`, `record_repayment`, `reverse_repayment` and `personal_ledger_snapshot` implement the ledger. The repayment RPC locks its debt row, checks the exact remaining amount, and saves atomically. Snapshot money is returned as decimal strings for display. Stored request IDs and device-persisted retry receipts protect unchanged retries after a lost response. Check Activity before changing inputs for a transaction with an uncertain outcome.

Online connectivity is required. The snapshot loads the whole personal book; introduce pagination as volume grows. Production backups, monitoring, SMTP, hosted concurrency tests and device validation remain operator setup.

## Verification

```powershell
npm run typecheck
npm run lint
npm test
npm run test:database
npx --yes expo-doctor
npx expo export --platform all
```

Database tests use real PostgreSQL/WASM via PGlite, with an Auth fixture. They run sequentially and cover exact repayment calculations, overpayment rejection, retry safety, immutable transactions, reversals, cross-account isolation, and separation from the original receivable tables. A real multi-connection concurrency test, hosted Auth/Edge flow, and phone tests still need your configured project/devices.

The [implementation record](docs/PHASES.md) contains validation results and known dependency audit findings. Its earlier phases document the superseded receivables prototype; the current personal-debt section takes precedence.
