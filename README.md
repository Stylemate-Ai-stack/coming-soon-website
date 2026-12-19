# StyleMate AI Coming Soon

Responsive landing page with a browser-local clothing-photo demo and a Supabase-powered email waitlist.

## What's included
- `index.html` — landing page, sample-weather label, waitlist and contact links.
- `privacy.html` — waitlist privacy notice and deletion/unsubscribe contact process.
- `favicon.svg` — StyleMate AI browser tab/bookmark icon.
- `style.css`, `app.js`, `config.js` — styling and functionality.
- `waitlist.sql` — schema/policy reference for the Supabase waitlist.

## Existing Supabase setup
The `config.js` in this package contains the public Supabase publishable key currently present in the live GitHub repository. It is a browser-safe publishable key, not a service-role secret. Keep the current working key if you update the file from another source.

Waitlist submissions store the email address, source label and creation timestamp in `public.waitlist`. The website does not expose an anonymous read policy. Deletion and unsubscribe requests are handled by contacting `t.stylemateai@gmail.com`; process the request by removing the matching row from the Supabase waitlist table.

## Demo privacy
The clothing-photo demo processes selected images in the browser and does not upload them. It produces a simple 2D outfit-board PNG, not an AI virtual try-on render.

## Publish on GitHub Pages
Upload/commit the updated files to the repository's publishing branch. Keep `index.html`, `privacy.html`, `favicon.svg`, `style.css`, `app.js` and `config.js` in the same published root. After deployment, hard-refresh the page or clear the browser cache to see the favicon.
