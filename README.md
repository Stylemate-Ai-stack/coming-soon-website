# StyleMate AI Coming Soon
Responsive landing page with a browser-local clothing-photo demo and Supabase-ready email waitlist.

## Demo
Open index.html or serve this folder locally. Add top/bottom/shoes images and create/download a PNG outfit board. Photos are processed locally and are not uploaded. This is a 2D collage preview, not AI virtual try-on or a ghost-mannequin render.

## Enable email waitlist
1. Run waitlist.sql in the existing Supabase project's SQL Editor.
2. Paste the project's public publishable/anon key into config.js (`supabaseAnonKey`). Never use a service_role/secret key in browser code.
3. Test a new email address. The email column is unique to prevent duplicates.

The Supabase project URL is prefilled. Before public launch, add a privacy notice, retention policy, and a process for waitlist deletion/unsubscription. Fonts load from Google Fonts; system fallbacks are provided.
