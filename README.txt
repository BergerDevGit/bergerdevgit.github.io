BERGER PORTFOLIO SITE
=====================

What's in this folder
---------------------
index.html   The whole website. All the text lives here.
audio/       The songs (MP3).
img/         Banner, logo mark, cover art and the watercolor backgrounds.

To preview: double-click index.html to open it in your browser.
(Fonts need an internet connection. Everything else works offline.)


Editing text
------------
Open index.html in VS Code (or any text editor).
Search for "EDIT:". Every block of visible text has one of these comments above it:
nav, intro, section headings, track notes, services, price, contact and footer.
Change the words between the tags, save, and refresh the browser.

  Example:  <h2>Range</h2>   ->   <h2>Genre range</h2>

Special characters: write & as &amp; inside text. Apostrophes and quotes are fine.


Your photo
----------
Save a photo as  img/portrait.jpg  and it replaces the "AJ" circle automatically.
A portrait (taller than wide) photo looks best.


Your starting price
-------------------
Search for "EDIT: your starting price" and replace "Ask for a quote" with your rate,
for example  $50 per minute.


Tracks
------
Each song is an <article class="trk"> block. Search for "TRACKS:".
  - Edit the <h3> title, the <p class="note"> line and the tags freely.
  - data-file   = path to the MP3 in the audio folder
  - data-id     = a short name with no spaces (must be different for every track)
  - data-cover  = (optional) artwork shown on the play button

Adding a new track:
  1. Export an MP3 (192 kbps is plenty) into the audio folder,
     e.g. audio/new-song.mp3
  2. Copy an existing <article> block, paste it where you want it, and change
     data-id, data-file, the title and the note.
  Its waveform draws itself once the site is online.
  (When you just double-click index.html, the browser blocks this, so new tracks
  show a flat placeholder waveform locally. They still play.)

Trails We Walked:
  1. Save the finished cut as audio/trails-we-walked.mp3
  2. In its <article>, add  data-file="audio/trails-we-walked.mp3"
  3. Delete <span class="tag">Coming soon</span>

Echoes in the Caverns (full version):
  1. Replace audio/echoes-in-the-caverns.mp3 with the new file (same name)
  2. Delete <span class="tag wip">Work in progress</span>
  3. Update its note.
  The old waveform is stored in the WAVEFORMS block near the bottom. To redraw it
  from the new file, delete the "echoes-in-the-caverns" line from that block.
  (If it's the last line, also remove the comma left at the end of the line above.)

The "Play the main theme" button plays whichever track id is in its
data-track="..." attribute.


Changing the look
-----------------
Colors are at the top of index.html, in the :root line:
  --teal, --deep (dark teal), --cyan, --gold (light yellow highlight)
Fonts: Cinzel (brand and name), Cormorant Garamond (headings), Source Serif 4 (text).
Banner: built from three layers so it can move with the parallax:
  img/banner-bg.jpg, img/banner-slime.png, img/banner-text.png
  (web-sized copies of your watercolor-bg-png, slime-png and BERGER-text-png).
  To swap one, replace the file with a new one of the same name, cropped the same way,
  or send the new full-size layer to Claude to prepare. img/berger-banner.jpg is the
  old single-image banner; the page no longer uses it.

Parallax (watercolor layers drifting with the mouse or phone tilt):
  Search index.html for "PARALLAX". Each layer has two px numbers (sideways, up-down);
  bigger numbers = more movement. Visitors with "reduce motion" turned on in their
  device settings get a still page. On iPhones, motion starts after the visitor's
  first tap, when Apple shows its "Allow motion access" prompt. Tilt only works on the
  live https site, not when you double-click index.html.
  The speckles on every watercolor section shimmer: three sets (img/glint-a/b/c.png)
  fade in and out as things move. Search "SHIMMER" in index.html and change the
  --glint numbers to make them fainter or brighter.


Link previews
-------------
When someone pastes your link into Discord, Twitter/X, iMessage or Slack, it shows
img/share-card.jpg with a title and description. Search index.html for
"LINK PREVIEWS". The two URLs there assume the site lives at
https://bergerdev.github.io/ . If you use a different address or a custom
domain, change both URLs to match, or the preview image won't show.
Previews only work once the site is online.


Putting it online (free)
------------------------
Any static host works because the site is just files. Two easy options:

GitHub Pages
  1. Create a new public repository on github.com (e.g. bergerdev.github.io)
  2. Upload everything in this folder (index.html, audio, img)
  3. Settings > Pages > Deploy from branch > main > / (root) > Save
  4. The site goes live at https://<your-username>.github.io/<repo-name>/
     (or https://bergerdev.github.io/ if you name the repo that way)

Netlify
  1. Go to app.netlify.com/drop
  2. Drag this whole folder onto the page. Done.

Both let you attach a custom domain later (e.g. bergermusic.com).
To update the live site, edit the files and upload or push them again.
