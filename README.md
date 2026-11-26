# MediaBuzz Marketing website starter

A responsive B2B agency site for GitHub Pages, with Supabase-ready enquiry capture, blog publishing, and an admin area.

## Project structure

- `index.html` — homepage and contact form
- `blog.html`, `post.html` — blog listing and article page
- `admin.html` — admin sign-in, article publishing and enquiry inbox
- `css/styles.css` — responsive design and animations/interactions styling
- `js/` — frontend logic and Supabase configuration
- `supabase/schema.sql` — database tables and Row Level Security policies

## Run locally

You can open `index.html` directly for the static preview. For a local server, from this folder run:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy to GitHub Pages

1. Create a GitHub repository, for example `mediabuzz-marketing`.
2. Upload the contents of this folder to the repository root (not the enclosing folder).
3. In repository Settings → Pages, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. GitHub will provide the published URL. Relative asset paths are used so the site works from a project-pages URL.

## Connect Supabase (needed for form, blog and admin)

1. Create a Supabase project.
2. Open SQL Editor and run `supabase/schema.sql`.
3. In Authentication, create an admin user with email/password.
4. Find that user's UUID in Supabase Authentication → Users, then run:

```sql
insert into public.admin_users (user_id) values ('PASTE-ADMIN-USER-UUID-HERE');
```

5. Copy the Project URL and **anon/public key** into `js/config.js`.
6. Never put a `service_role` key in frontend code or commit it to GitHub.
7. Open `admin.html` and sign in. Only UUIDs inserted into `admin_users` are authorized by the RLS policies.

## Important production notes

- The frontend is static; Supabase supplies the database and authentication.
- Add CAPTCHA/rate limiting or an edge function before relying on public lead forms at scale. Client-side validation is not spam protection.
- The current article editor stores plain text content. Do not render user-authored HTML without sanitization.
- Replace placeholder copy with your verified agency details, contact information, service scope and real case studies. Do not publish invented client results.
- Use a custom domain only after you have purchased/configured it; GitHub Pages supports custom domains.
