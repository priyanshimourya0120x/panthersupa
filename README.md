# Panther TMS

The existing public website pages and visual theme are retained. This package uses Flask with Supabase PostgreSQL for the administrator workspace and client records.

## Project structure
Open the inner `panther-tms-redesign` folder in VS Code. The Flask entry point is `app.py`.

## Supabase setup
1. Create a Supabase project.
2. In Supabase SQL Editor, run the contents of `schema.sql`. The Flask app also creates these tables automatically at startup.
3. In Supabase **Connect**, choose the **Session pooler** connection method and copy the URI.
4. Set the URI as `DATABASE_URL` in your local `.env` and in Render Environment. Replace the password placeholder with your database password. Keep this value secret; do not put it in browser JavaScript or commit it to GitHub.

## Local setup (Windows PowerShell)
```powershell
py -m venv venv
.\venv\Scripts\Activate.ps1
py -m pip install -r requirements.txt
Copy-Item .env.example .env
```
Edit `.env` with your Supabase `DATABASE_URL` and a long random `SECRET_KEY`. Then run:
```powershell
py app.py
```
Open `http://127.0.0.1:5000`. The public marketing website is at `/index.html`.

## Create the first admin account
After configuring `.env`, run:
```powershell
py app.py create-admin "Panther Admin" admin@yourcompany.com "Use-A-Strong-Password-Here"
```
Use your own email and a unique password of at least 12 characters.

## Render deployment
- Build command: `pip install -r requirements.txt`
- Start command: `gunicorn app:app`
- Add `DATABASE_URL` (Supabase Session Pooler URI), `SECRET_KEY` (long random value), and `COOKIE_SECURE=true` under Render Environment.
- The app initializes its schema when Gunicorn imports the Flask app. Check `/health` after deployment; it should return `{"status":"ok","database":"connected"}`.

## Admin panel
- Open `/admin`.
- Admin login is separate from the client login.
- Trips, Vehicles, Drivers and Finance modules use the common `tms_records` table and support add, edit, delete and date/year/month/week filters.
- Website enquiries and user accounts remain accessible in their existing admin sections.
- A demo account is created automatically for demonstration purposes:
  - Username: `demo@panthertms.local`
  - Password: `PantherDemo2026!`

## Important notes
- This is a fresh database setup. Since no previous MySQL database or export was provided, there are no MySQL records to migrate.
- The demo account is not an administrator. Create your own admin account using the command above.
- Forgot-password email is not enabled because no mail provider credentials were supplied.
- Keep the Supabase database connection URI private. Never expose it in frontend JavaScript or commit it to GitHub.
