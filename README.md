# Vitally

Your health, in one view: daily logs, medications, lab results, reports, family history and more.

## Status

- Prototype: everything is currently saved in the browser only.
- Next: login and cloud storage with Supabase (Mumbai region), hosted on Vercel.

## Safety rules for this project

- Never put the Supabase **secret / service_role** key anywhere in this project.
- Settings that must stay private go in `.env` / `config.local.js`, which `.gitignore` keeps off GitHub.
