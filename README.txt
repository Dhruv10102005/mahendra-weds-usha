Mahendra weds Usha - wedding invitation website
================================================

This folder is a complete static website. There is no server code or database:
upload the whole folder as it is and open index.html.

Files
  index.html          the whole site (layout, animations, text and settings)
  *.jpg / *.webp      pictures used by the site
  music.mp3           background song (starts when the guest taps the palace doors)

Keep every file in the same folder, next to index.html. Do not rename them.

Hosting options (all free)
  Netlify:       go to app.netlify.com/drop and drag this folder onto the page.
  Render:        create a new "Static Site", upload this folder (or push it to a
                 GitHub repo), leave the build command empty and set the publish
                 directory to the folder itself.
  GitHub Pages:  put these files in a repository, then Settings > Pages > deploy
                 from the main branch.
  Vercel:        "Add New Project", import the folder or repository, framework "Other".

Editing details
  Open index.html in any text editor and search for "WEDDING CONFIG".
  Names, venue, ceremony dates and times are in that block.
  Set timingsAreDraft to false once the times are final, to hide
  "Timings to be confirmed".

Link preview on WhatsApp
  For a picture to show when the link is shared, change the line
    <meta property="og:image" content="gate.jpg">
  to the full address after hosting, for example
    <meta property="og:image" content="https://your-site.netlify.app/gate.jpg">

Notes
  - Fonts load from Google Fonts, so the site needs an internet connection.
  - Phones only allow sound after a tap, so the music starts when the guest
    taps the doors.
  - Opening index.html straight from your computer works for a preview, but the
    scratch heart and music behave best once it is hosted online.
