MojaFi website — FINAL package (Oct 31, 2026)
==============================================

WHAT IS WHAT
  index.html     -> the website (single file, works offline: double-click to open)
  og-image.jpg   -> share-preview image (WhatsApp/Facebook). Keep next to index.html when uploading
  backups/       -> every earlier version (NEVER upload these)
  source/        -> everything needed to rebuild/change the site (logos, photos, fonts, mascots)

WHEN YOU GO ONLINE (cPanel > File Manager > public_html)
  1. Rename any old index.html there to index-old.html
  2. Upload index.html + og-image.jpg only
  3. Hard-refresh (Ctrl+Shift+R). Facebook Sharing Debugger > "Scrape Again" to refresh share preview
  The site's address inside the file is https://mojafi.com.bd/ (canonical + share tags).
  If you launch on another domain first, tell Claude (or search & replace "mojafi.com.bd" in index.html).

THINGS TO CHECK BEFORE GOING LIVE
  - The top banner says "আমরা এখন রাস্তায়" (we are on the street now). Publish only when the cart is really running.
  - Menu photos are reference visuals. Replace with your own food photos when ready:
    put new JPGs (1600px wide or more) in source/photo_src/ (same file names), then see "REBUILD" below.
  - Live-location buttons all open https://linktr.ee/MojaFi. To change: search index.html for  const LOC_URL=
  - Contact: WhatsApp +880 1846-829909; Instagram mojafi.food; Facebook MojaFi.food; TikTok @mojafi_food;
    YouTube @MojaFii; LinkedIn company/mojafi  (confirm these are all correct before launch)
  - Certificates: only partner/issuer LOGOS are shown (ICCA Dubai, Unilever Food Solutions, WACS, Cloud Assess,
    eFoodHandlers, Safefood). No certificate images are on the site, by your choice.

REBUILD (optional, needs Python 3)
  cd source ; python3 build.py   -> creates source/index.html from template4.html + assets

CHECKS DONE ON THIS VERSION
  6 automated test suites (481 checks) pass; no console errors; no blurry images; no overflow/clipped text or
  overlapping stickers at 13 screen widths (320-1920px); text contrast >= WCAG AA; keyboard + popup work.

--- Nov 2 final check updates ---
* Contrast fixes (WCAG AA), landscape-phone layout, Safari/old-iPhone fallbacks
* Off-screen animations pause automatically (smoother on slow phones)
* Search-engine info (JSON-LD) added

--- Nov 3 SEO update ---
* New title/description, Twitter+OG cards, hreflang, robots meta
* Structured data (Organization, WebSite, FAQ) for Google
* robots.txt, sitemap.xml, logo.png added -> upload ALL of these next to index.html
* Keyboard "skip to content" link added

--- Nov 3 FAST BUILD (important) ---
* index.html এখন ছোট (150KB); ছবি/font আলাদা "assets" folder-এ। 
  => index.html আর assets folder সবসময় একসাথে রাখতে হবে (pendrive-এও)।
* Online করতে হলে এই folder-এর সব কিছু (assets সহ, .htaccess সহ) host-এর public_html-এ upload করো।
  Files: index.html, assets/, og-image.jpg, logo.png, favicon.ico, robots.txt, sitemap.xml, 404.html, .htaccess
* standalone/index-single-file.html = পুরনো এক-ফাইলের version (শুধু একা খুলে দেখানোর জন্য, ৩MB, online-এ দিও না)
* Host-এ "Force HTTPS" চালু করে দিও (cPanel: Domains > Force HTTPS Redirect)।
* Online হওয়ার পর: Google Search Console-এ domain verify করে sitemap.xml জমা দাও।

--- Nov 3 UX update ---
* Phone-এ menu এখন ২ column (page ছোট হয়েছে, scroll কম)

--- Dec 31, 2026: new menu pictures + light 3D ---
* index.html is now the master file. Edit it directly. source/template4.html, menu_data.js, photos.json and photo_src are the
  older Nov 3 copies and do NOT contain this update: do not run build.py over index.html.
* New pictures: assets/menu/  <name>.webp = photo, <name>-big.webp = popup, <name>-cut.webp / -cut-s.webp = food without background.
* Menu: which picture is on a card = COVER, what is inside a category = ITEMS (both in index.html, search "const COVER").
* No prices, no ordering, no add-ons on the site (owner's decision).
* standalone/index-single-file.html was rebuilt from this version, for showing without the assets folder.
* QR code: assets/qr-mojafi-net.webp in the footer, the approved v3 SAFE design, opens https://mojafi.net (checked with two scanners).
* K-Dog (Gopon Prem, Ek Kamod) has its own row under the nine categories. Combo offers are left out on purpose: offers change.

SHARP LOGO (31 Dec 2026) - waiting for JJ's approval
  Both logos are made again from the owner's own Illustrator files; the design is unchanged.
  assets/logo-mojafi-480 / -900 / -1800.webp : header + loading / hero on phones and normal screens / hero on big, high-density screens
  assets/logo-arabic-600 / -1200.webp        : footer
  assets/icon-192.png, logo.png (512), favicon.ico : browser tab, phone icon, Google
  og-image.jpg                               : share picture
  The hero logo no longer gets 3D scaling (it softened the edges); the stickers around it still move.
  The master vector files are NOT kept here, because this folder is public.

ROLLER KOSTER ANDA + SIGNATURE (1 Jan 2027) - JJ's QC passed
  New pictures from JJ: 3 egg rolls on sticks, made in the egg roll machine (not a wrap).
  assets/menu/classic-ride(.webp / -big / -cut / -cut-s) and loaded-ride.webp, the one-file copy, and the old copies in source/.
  MojaFi Signature: Mini-Fi Burger and Choto Gopon Prem are one big banner each. Words unchanged, no price, no add-ons.
  Egg roll has no bread: "egg roll-এর রুটি" is now "egg roll" (menu pop-up, home-made card, FAQ, Google data).

--- Jan 1, 2027: small movements ---
* Popup opens from the clicked card, category tabs inside it with a gliding pill, buttons lean to the mouse (computer only),
  a light sweep while a picture is loading. All of it is in index.html under "Jan 1, 2027: small movements".
* Footer: only the QR, bigger (300 px). The line under the sauces about reference pictures is gone. Popup, tabs and the rest as above.
