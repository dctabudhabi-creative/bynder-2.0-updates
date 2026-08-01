BYNDER 2.0 — SCROLLING PRESENTATION
DCT Abu Dhabi · Media Hub · 2026
====================================================================

WHAT'S IN THIS FOLDER
--------------------------------------------------------------------
index.html            The full presentation. All fonts, images, CSS
                      and scripts are embedded — the only external
                      files it needs are the two below.
preview.jpg           1200x630 social share image used by the link
                      preview (Open Graph / Twitter Card).
destination-loop.mp4  Hero background video. Kept as a separate file
                      so the HTML stays a manageable size. The first
                      frame is embedded in index.html as the poster,
                      so the hero looks correct before the video
                      finishes loading.
readme.txt            This file.

All three files must stay in the SAME directory, with these exact
filenames. Do not rename them.


PUBLISHING TO GITHUB PAGES
--------------------------------------------------------------------
1. Create a repository (or use an existing one).
2. Copy index.html, preview.jpg and destination-loop.mp4 into the
   root of the branch you will publish (or into a /docs folder).
3. In the repository: Settings > Pages.
4. Under "Build and deployment", set Source = "Deploy from a branch",
   pick your branch and folder (/ root or /docs), then Save.
5. Wait 1-2 minutes. The site publishes at:
      https://<username>.github.io/<repository>/

No build step, no dependencies, no package.json required.


IMPORTANT — MAKE THE LINK PREVIEW IMAGE WORK
--------------------------------------------------------------------
Slack, LinkedIn, WhatsApp, Teams and most other platforms require an
ABSOLUTE url for the share image. The file currently uses a relative
path, which works in some places but not all.

Once you know your live URL, open index.html in a text editor and
replace every occurrence of

      content="preview.jpg"

with your full url, for example

      content="https://<username>.github.io/<repository>/preview.jpg"

There are four of them, all near the top of the file:
      og:image
      og:image:secure_url
      twitter:image
      (and the canonical link, which you can set to your page url)

Save, re-upload, then re-scrape the link so the platforms refresh
their cache:
      Facebook / WhatsApp:  developers.facebook.com/tools/debug/
      LinkedIn:             linkedin.com/post-inspector/
      Twitter / X:          cards-dev.twitter.com/validator
      Slack: post the link, then edit and re-post to refresh.


CURRENT METADATA
--------------------------------------------------------------------
Title:        Bynder 2.0
Description:  The content hub, reimagined.
Site name:    DCT Abu Dhabi — Media Hub
Theme colour: #003451 (Seaport)
Image:        preview.jpg, 1200x630, image/jpeg

To change the title or description, edit these tags near the top of
index.html: <title>, description, og:title, og:description,
twitter:title, twitter:description.


VIEWING IT LOCALLY
--------------------------------------------------------------------
Double-clicking index.html works in most browsers. If the background
video does not autoplay locally, serve the folder over http instead:

      python3 -m http.server 8000

then open http://localhost:8000

(Browsers block some media when a page is opened via file://.
Nothing is wrong with the file.)


ABOUT THE PRESENTATION
--------------------------------------------------------------------
Seven scroll-driven sections:
      01  Hero — looping destination film
      02  A smarter homepage
      03  Interactive guidelines
      04  Bynder Express — share files fast
      05  Governance workflows
      06  AI-powered search
      07  The numbers, then the call to action

Navigation: scroll, or use the section markers (right side on
desktop, along the bottom on mobile). Each section animates as it
enters the screen; the closing figures count up.

Fully responsive — sections are auto-scaled to fit any phone screen,
and horizontal scrolling is locked so the page only moves vertically.

Best viewed in a current version of Chrome, Safari, Edge or Firefox.


CREDITS
--------------------------------------------------------------------
Department of Culture and Tourism — Abu Dhabi
Experience Abu Dhabi brand system: Abu Dhabi Basis typeface,
Seaport / Sea / Sunset / Flamingo palette.
Media Hub: https://mediahub.dctabudhabi.ae
