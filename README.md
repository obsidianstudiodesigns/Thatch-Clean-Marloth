# Thatch Clean Marloth

Website for Thatch Clean (Andre Wiid), eco thatch cleaning specialists in Marloth Park, Mpumalanga: thatch fumigation, deep thatch vacuuming, freshener mist, beam and deck restoration, and home maintenance.

Live: https://obsidianstudiodesigns.github.io/Thatch-Clean-Marloth/

- Static HTML, CSS and JavaScript with no build step, hosted on GitHub Pages from `main`.
- Content comes from the business's Facebook page and flyers (services, the three-step process, client comments, contact details).
- Photos and video are the client's own (supplied in `Content/`, copied to `_source/client/`, both git-ignored). The client does not want AI images, with one exception: the three worker photos in How it works (fumigating, vacuuming, misting) were asked to stay. Their sources are in `_source/gen/`. The deck and beam before/after pictures are cropped from their "From weathered to wow" flyer.
- The video (`assets/video/thatch-vacuuming.mp4`) is compressed from their WhatsApp clip and plays muted while on screen, with controls for sound.
- `tools/build_logo.py` redraws the flyer logo (house outlines, THATCH CLEAN lettering, tagline, canister vacuum) as SVG in flyer colours (`logo.svg`, `logo-header.svg`) and a lifted version for navy (`logo-light.svg`, `logo-header-light.svg`).
- `tools/build_assets.py` compresses the video, makes the WebP images, favicons (the logo's house roofs), the icon sprite and the WhatsApp/social share image (`assets/img/og-share.jpg`) from the raw files in `_source/` (not in git).
- `tools/build_pages.py` makes the privacy policy, terms, 404, robots.txt, sitemap.xml and the manifest.
- The quote form has no backend: it opens WhatsApp to 082 563 1277 with the message filled in.
- Look: light pages with brand-navy colour blocks, flyer gold buttons and the flyer's arch window in the hero. Deliberately light only (no dark mode) so it stays distinct from the darker client sites.
- Fonts: Bricolage Grotesque and Montserrat (self-hosted, OFL; Montserrat matches the logo tagline). Icons: Phosphor (MIT).

## To confirm with the client

- Which email to show: the Facebook page lists wiidandre59@gmail.com, one flyer shows willandres9@gmail.com. The site uses the Facebook one.
- Whether 066 205 6008 should be labelled "Office" or with a person's name.
- Names (or permission) for the three client comments, which are shown unattributed.
- Quote validity (terms default to 30 days) and data retention periods in the privacy policy.
- Whether they want a custom domain.

Designed by [Obsidian Studio Designs](https://obsidianstudiodesigns.co.za/).
