# Kellvyn Aj D. Balatbat Portfolio

React + Vite front end, SQLite database (via libSQL), Vercel serverless API.

```
src/            React app (components, styles, content, config)
api/            Vercel serverless functions: /api/portfolio and /api/contact
db/             schema.sql and seed.mjs
public/         put me.jpg and cv.pdf here
```

## 1. Run it locally

```bash
npm install
cp .env.example .env      # Windows: copy .env.example .env
npm run db:seed           # creates local.db (SQLite) from src/data/content.js
npm run dev               # front end only, http://localhost:5173
```

`npm run dev` uses the bundled content, so the site works without the API.
To run the API and database too (contact form, content from SQLite):

```bash
npm i -g vercel
vercel dev                # or: npm run dev:full
```

## 2. Add your own details

- `src/config.js`: portrait, CV link, email, GitHub, LinkedIn, Facebook.
  Put `me.jpg` and `cv.pdf` in `public/` and use `"/me.jpg"` and `"/cv.pdf"`.
- `src/data/content.js`: skills, projects, experience, education.
  After editing, run `npm run db:seed` to refresh the database.
- Education is a placeholder until you add your school and years.

## 3. Deploy on Vercel

Vercel cannot keep a writable SQLite file: serverless storage is read-only and temporary.
Use **Turso**, which is hosted SQLite (libSQL) and works with this project unchanged.

1. Create a free account at turso.tech and install the CLI.
2. Create the database and a token:
   ```bash
   turso auth login
   turso db create kellvyn-portfolio
   turso db show kellvyn-portfolio --url        # libsql://...
   turso db tokens create kellvyn-portfolio     # token
   ```
3. Seed the remote database from your computer:
   ```bash
   # macOS / Linux
   TURSO_DATABASE_URL="libsql://..." TURSO_AUTH_TOKEN="..." npm run db:seed
   # Windows PowerShell
   $env:TURSO_DATABASE_URL="libsql://..."; $env:TURSO_AUTH_TOKEN="..."; npm run db:seed
   ```
4. Push the project to a GitHub repository (`.env` and `*.db` are git-ignored).
5. In Vercel choose **Add New > Project**, import the repository. The Vite preset is detected.
6. Under **Settings > Environment Variables** add:
   - `TURSO_DATABASE_URL`
   - `TURSO_AUTH_TOKEN`
   - `ADMIN_TOKEN` (any long random string)
7. Deploy. Later pushes to `main` redeploy automatically.

Command line alternative: `vercel` then `vercel --prod`.

## 4. Receive messages in Gmail

Every message from the contact form and the chat assistant is emailed to your Gmail (and also saved to the database).

1. Turn on 2-Step Verification for the Google account.
2. Create an App Password at https://myaccount.google.com/apppasswords and copy the 16 characters.
3. In Vercel, **Settings > Environment Variables**, add `GMAIL_USER` (kellvsbalatbat66@gmail.com) and `GMAIL_APP_PASSWORD`.
4. Redeploy. Pressing Reply in Gmail answers the visitor directly.

Check **Vercel > Logs** if no email arrives. Look in Spam the first time.

## 5. Read saved messages

```bash
curl https://YOUR-SITE.vercel.app/api/contact -H "Authorization: Bearer YOUR_ADMIN_TOKEN"
```

Or in Turso: `turso db shell kellvyn-portfolio "SELECT * FROM messages ORDER BY id DESC"`.

## Notes

- If the API or database is unreachable, the site falls back to the content in `src/data/content.js`.
- The contact endpoint validates input and has a honeypot field. It has no rate limit, so add one (for example Vercel Firewall rules) if you get spam.
- Replace the education placeholder, and check the "fiber optic and copper cabling" line against your CV.
