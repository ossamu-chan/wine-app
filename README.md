# My Wine Cellar

A single-file wine cellar app that stores wine records locally and can also sync them to Supabase for sharing across Mac and iPhone.

## How it works

- The app is a static HTML/CSS/JS page.
- It stores data in browser localStorage by default.
- If you enter a Supabase URL and anon key, it will also sync the wine list to a Supabase table.

## Deploy to GitHub Pages

1. Push this folder to a GitHub repository.
2. Open the repository on GitHub.
3. Go to Settings → Pages.
4. Select the main branch and the root folder.
5. Save. Your app will be available at:
   `https://<your-username>.github.io/<repository-name>/`

## Supabase setup

1. Create a Supabase project at https://supabase.com/
2. Open SQL Editor.
3. Run this SQL:

```sql
create table if not exists public.wines (
  id text primary key,
  payload jsonb not null,
  updated_at timestamptz not null default now()
);

alter table public.wines enable row level security;

create policy "allow_public_read_write"
  on public.wines
  for all
  using (true)
  with check (true);
```

4. In Project Settings → API, copy:
   - Project URL
   - anon public key

5. Open the app in your browser.
6. Paste the URL and anon key into the sync panel.
7. Click "設定を保存" and then "今すぐ同期".

## Notes

- The app compresses uploaded images before saving them, but large photo sets can still be heavy.
- The app keeps working locally even if Supabase is not configured.
- For full sharing across devices, use the same Supabase settings on each device.
