LUNEC · The Blueprint questionnaire
===================================

Files
  index.html   Interactive client questionnaire (First-time & Established business editions)
  link.html    Personal client link generator (edition, name, return-by date, shared folder)
  thanks.html  Backup thank-you page (used if JavaScript is disabled)
  assets/      LUNEC logo

Deploy on Netlify (recommended: auto-update without zips)
  Option A (GitHub auto-deploy):
    1. Push this folder to a private GitHub repository.
    2. In Netlify: Add new project > Import an existing project > GitHub (publish directory: .).
    3. Open Forms > Enable form detection, then trigger one redeploy so Netlify scans all fields.
    4. Project configuration > Notifications > Form submission notifications > Add notification > Email.
    5. Future edits: save changes and git push. Netlify updates automatically.

  Option B (Netlify CLI):
    Run `netlify login`, `netlify link`, then `netlify deploy --prod` from this folder.

  Option C (Manual drag-and-drop):
    Drag this folder into Netlify Deploys (enable Form detection, then drag once more).

Sending to a client
  Open https://YOUR-SITE.netlify.app/link.html, pick the edition, enter their details, and copy the link.

Fallback studio email
  Set STUDIO_EMAIL near the bottom of index.html.
