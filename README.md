# FDE Envelope Tracking & Management System

Production-oriented internal enterprise web application for the **Flight Operations Department** to manage, track, store, retrieve, and monitor Flight Data Envelope (FDE) packages.

- **Authentication**: Firebase Authentication (Email/Password, self-registration as read-only viewer, Remember Session, Password Reset)
- **Database & Storage**: Supabase PostgreSQL + Supabase Storage (`fde-checklists` private bucket)
- **Server-Side Business Logic**: PostgreSQL Atomic RPCs + Supabase Edge Functions (verifying Firebase Auth ID Tokens cryptographically via JWKS)
- **Frontend**: React 18, TypeScript, Vite, Tailwind CSS, Lucide React, Recharts, SheetJS (`xlsx`), `qrcode`, `html5-qrcode`, `jspdf`, `date-fns`

---

## 1. Environment Variables (`.env`)

Copy `.env.example` to `.env` and fill in your project keys:

```env
VITE_FIREBASE_API_KEY=your-firebase-api-key
VITE_FIREBASE_AUTH_DOMAIN=your-project-id.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your-project-id
VITE_FIREBASE_APP_ID=your-firebase-app-id

VITE_SUPABASE_URL=https://your-project-ref.supabase.co
VITE_SUPABASE_ANON_KEY=your-supabase-anon-key

VITE_ORG_NAME=Flight Operations Department
VITE_APP_TITLE=FDE Envelope Tracking & Management System
```

---

## 2. Firebase Auth Configuration

1. Create a Firebase project at [https://console.firebase.google.com](https://console.firebase.google.com).
2. Enable **Authentication -> Sign-in method -> Email/Password**.
3. Register a Web App to obtain `apiKey`, `authDomain`, `projectId`, and `appId`.
4. Public registration is enabled. Every new account is created with the `viewer` role and no elevated permissions; administrators can later change access through **User Management**. Bootstrap the initial administrator separately using `supabase/seed_admin.sql`.
5. Generate a Firebase Service Account JSON (**Project Settings -> Service Accounts -> Generate new private key**) so the `admin-users` Edge Function can create/disable Firebase Auth accounts.

---

## 3. Supabase Database, RLS & Storage Setup

1. Create a Supabase project at [https://supabase.com](https://supabase.com).
2. **Link Firebase Auth as Third-Party Auth in Supabase**:
   - In Supabase Dashboard -> **Authentication -> Sign In / Providers -> Third-Party Auth**, add **Firebase Auth** and enter your `FIREBASE_PROJECT_ID`.
   - This allows Supabase RLS (`auth.jwt() ->> 'sub'`) to verify Firebase ID Tokens seamlessly on all read queries.
3. Run the SQL migrations in order in the Supabase SQL Editor (or via `supabase db push`):
   - `supabase/migrations/001_initial_schema.sql`
   - `supabase/migrations/002_rls_and_storage.sql`
   - `supabase/migrations/003_excel_import_column_aliases.sql`
   - `supabase/migrations/004_firebase_rls_role_targets.sql`

### Database Tables Overview
- `users`: Staff profiles, roles (`administrator` | `staff` | `viewer`), granular `permissions` JSONB, `is_active`.
- `cabinets` & `shelves`: Active/inactive physical storage locations (deletion restricted by FK; deactivated instead).
- `id_sequences`: Concurrency-safe `SELECT ... FOR UPDATE` Package ID sequence counter (`FDE-2026-001`, ...).
- `qr_codes`: Shared QR register (`AVAILABLE` | `ASSIGNED` | `CANCELLED`) used by both Individual & Bulk QR workflows.
- `packages`: Package metadata, 3-calendar-month `disposal_due_date`, lifecycle status (`AWAITING_STORAGE` | `STORED` | `PENDING_DISPOSAL` | `DISPOSED`).
- `fde_records`: Individual searchable flight envelope rows indexed on `(UPPER(flight_number), flight_date)` and `package_id`.
- `storage_history` & `disposal_history`: Complete physical storage, movement, and manual disposal logs.
- `audit_logs`: Protected append-only audit trail (PostgreSQL trigger blocks `UPDATE` and `DELETE`; RLS restricts `SELECT` to admins / `view_audit_logs`).
- `settings`: Singleton configuration (retention months, warning thresholds, prefix, fleet types, Excel column aliases).

---

## 4. Supabase Edge Functions Setup

Deploy all 7 Edge Functions (`supabase/functions/`):
- `auth-session`
- `qr-manage`
- `package-register`
- `package-store`
- `package-dispose`
- `admin-users`
- `admin-settings`

Set Edge Function secrets via Supabase CLI:

```bash
supabase secrets set \
  FIREBASE_PROJECT_ID="your-firebase-project-id" \
  FIREBASE_CLIENT_EMAIL="firebase-adminsdk-xxxx@your-project.iam.gserviceaccount.com" \
  FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n"
```

(`SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` are automatically injected by Supabase into Edge Functions.)

Deploy commands:

```bash
supabase functions deploy auth-session --no-verify-jwt
supabase functions deploy qr-manage --no-verify-jwt
supabase functions deploy package-register --no-verify-jwt
supabase functions deploy package-store --no-verify-jwt
supabase functions deploy package-dispose --no-verify-jwt
supabase functions deploy admin-users --no-verify-jwt
supabase functions deploy admin-settings --no-verify-jwt
```

> **Note on `--no-verify-jwt`**: Because the app uses **Firebase Auth** tokens (not Supabase-issued JWTs), each Edge Function performs its own cryptographic Firebase JWKS verification in `supabase/functions/_shared/auth.ts` (`verifyFirebaseActor`) against Google's public JWKS and your `FIREBASE_PROJECT_ID`.

---

## 5. First Administrator Account Setup

1. In **Firebase Console -> Authentication -> Users**, click **Add user** and create your initial administrator email and password.
2. Copy the generated **User UID**.
3. Open `supabase/seed_admin.sql`, replace `<FIREBASE_ADMIN_UID>` and email, and run it in the **Supabase SQL Editor**.
4. Log in to the application with those credentials. Other users can register from the sign-in page and receive read-only `viewer` access by default; administrators can change roles later in **User Management**.

---

## 6. Local Development & Deployment

```bash
npm install
npm run lint
npm test
npm run dev
```

To build for production:

```bash
npm run build
```

### GitHub Pages

The repository includes a GitHub Actions workflow that builds and publishes the frontend from the `main` branch. The repository name must remain `fde-tracking-system` to match the Vite base path in `vite.config.ts`.

1. In the repository, open **Settings -> Pages** and set the source to **GitHub Actions**.
2. In **Settings -> Secrets and variables -> Actions**, add these repository secrets using the Firebase web app settings and Supabase project API settings:
   - `VITE_FIREBASE_API_KEY`
   - `VITE_FIREBASE_AUTH_DOMAIN`
   - `VITE_FIREBASE_PROJECT_ID`
   - `VITE_FIREBASE_APP_ID`
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
3. Push changes to `main`, or run **Deploy to GitHub Pages** from the Actions tab.
4. Add the Pages hostname (for example, `<your-github-username>.github.io`) to Firebase Authentication's **Authorized domains**.

The `VITE_*` values are frontend configuration and are included in the published JavaScript. Use only the Firebase web app key and Supabase publishable/anon key; never put a Firebase service-account private key, `FIREBASE_PRIVATE_KEY`, or Supabase service-role key in GitHub Actions. This workflow publishes only the frontend; Supabase migrations and Edge Functions remain deployed in Supabase.

For other static hosts, deploy the `dist/` directory and configure SPA fallback routing to `index.html`.

---

## 7. Verification & Testing Checklist

- **Authentication**: Unauthenticated access redirects to `/login`; public registration creates active `viewer` profiles only; deactivated users are blocked at login; logout logs `USER_LOGOUT`.
- **RBAC**: `viewer` cannot access Pack FDE, Store FDE, QR Management, Disposal, User Management, or Settings; `staff` permissions obey custom JSONB overrides.
- **QR & Concurrency**: Bulk QR creates `AVAILABLE` records without creating packages; two simultaneous Pack FDE submissions using the same QR code cannot both succeed (`FOR UPDATE` lock in `rpc_register_package`).
- **Excel Validation**: Missing columns, empty flight number/date, invalid availability, duplicate `(flightNumber, flightDate)`, envelope count mismatch, and out-of-range dates block submission and allow downloading the validation error report.
- **Retention**: `disposal_due_date` is strictly 3 calendar months from `end_date` (e.g., `2026-12-05 -> 2027-03-05`, `2026-11-30 -> 2027-02-28`). Storing or moving a package never resets `disposal_due_date`. Overdue packages flag as `PENDING_DISPOSAL` and NEVER auto-transition to `DISPOSED`.
- **Storage & Bulk Storage**: Cabinet/Shelf only assigned in Store FDE; inactive locations cannot be selected; bulk storage isolates invalid/already-stored packages without failing valid ones.
- **Audit Logs**: Attempting `UPDATE` or `DELETE` on `audit_logs` raises an exception at the database trigger level.
