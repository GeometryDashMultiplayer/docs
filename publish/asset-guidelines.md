---
title: "Asset guidelines"
description: "The rules for banners, thumbnails, logos, item icons, ads and videos on GDMP."
---

<!-- Made from the GDMP API spec by the GDMP team (website/scripts/sync-docs.mjs). Fixes welcome: the team carries them into the spec. -->
**Status:** binding for every asset uploaded through the GDMP Creator Hub. Version 1, 2026-11-30.

These rules cover the images and the video that represent an experience in the GDMP launcher: the **banner**, the
**thumbnails**, the **gallery images**, the **logo**, the **item icons** (game passes and developer products), the
**ad creatives** and the **video**. The hub checks the technical rules automatically when you upload. GDMP staff
review the content rules before anyone except you can see the asset.

The keywords **MUST**, **MUST NOT** and **SHOULD** mean what they mean in RFC 2119. A MUST that is broken gets the
upload refused or rejected. A SHOULD is strong advice: an asset that ignores it can still be approved, but it will
perform worse.

---

## 1. Summary table

| Asset | Count | Aspect ratio | Size (pixels) | Formats | Max file | Where it shows |
|---|---|---|---|---|---|---|
| **Banner** | 0 or 1 (when empty: the first thumbnail) | **16:9** | min 1280×720, recommended **1920×1080**, max 3840×2160 | PNG, JPEG, WebP | 8 MB | first slide of the experience page; the Home "Continue" hero (cropped, §3.2) |
| **Thumbnail** | 1 to 10 | **16:9** | min 960×540, recommended **1920×1080**, max 3840×2160 | PNG, JPEG, WebP | 8 MB | the experience cards in Home, Discover and search. With 2 or more, GDMP tests them against each other (§9) |
| **Gallery image** | 0 to 10 | **16:9** | min 1280×720, recommended **1920×1080**, max 3840×2160 | PNG, JPEG, WebP | 8 MB | the carousel on the experience page, after the banner |
| **Logo** | 0 or 1 (an automatic one when empty, §7) | **1:1** | min 512×512, recommended **1024×1024**, max 2048×2048 | PNG, JPEG, WebP | 4 MB | server lists, the session dock, small tiles, Discord presence, the Creator Hub |
| **Item icon** | 1 per game pass / developer product (optional) | **1:1** | min 256×256, recommended **512×512**, max 1024×1024 | PNG, JPEG, WebP | 2 MB | the experience's store, the purchase prompt, receipts |
| **Ad creative** | 1 per ad (or a thumbnail reused) | **16:9** | min 960×540, recommended **1920×1080** | PNG, JPEG, WebP | 8 MB | "Sponsored" cards in Home, Discover and search (§10) |
| **Video** | 0 or 1 | **16:9** | min 1280×720, recommended **1920×1080**, max 1920×1080 | **MP4 (H.264 video; AAC audio or no audio)** | 60 MB | autoplays muted in the Home hero after the banner loads; replaces the thumbnail while a card is hovered |

The ratio is checked with a tolerance of ±1 %. The Creator Hub crops every image to the exact ratio before
uploading, so an image you crop there always passes.

---

## 2. Technical rules (checked by the hub; a failed check refuses the upload)

1. **Real files only.** The hub reads the file's own header, not its name. A file whose content is not the format
   it claims is refused. Animated GIF, APNG, animated WebP, SVG, HEIC, AVIF, BMP and TIFF are refused.
2. **Ratio and size** exactly as in the table (±1 %). Upscaled images MUST NOT be uploaded to reach the minimum: a
   720p capture stretched to 1080p looks blurry and gets rejected in review.
3. **Colour.** Use sRGB. Images MUST NOT be CMYK, and SHOULD NOT carry wide-gamut ICC profiles (the launcher shows
   sRGB). PNG at 8 bits per channel. Images with transparency are accepted. The launcher puts the banner,
   thumbnails, gallery and ads on a dark background (`#060E1A`). It shows logos and item icons as they are.
4. **Metadata is removed.** The hub strips EXIF, XMP, GPS, comments and text chunks from every image before storing
   it. This protects you: a phone photo can carry where it was taken.
5. **Video.**
   * Container MP4. Video codec H.264 (AVC), 8-bit 4:2:0, constant frame rate 24, 25, 30, 50 or 60 fps.
   * Length **at least 5 seconds and at most 30 seconds**.
   * Resolution 1280×720 up to 1920×1080, 16:9.
   * Audio is optional: AAC-LC, or no audio track at all. **The launcher always plays the video muted, with no player
     controls.** Keep the audio in the file anyway (a future page may use it), but the video MUST work silent:
     nothing important may be said only out loud.
   * The `moov` atom SHOULD come first ("fast start" / `-movflags +faststart`), so the video starts while it
     downloads.
   * Recommended export: `ffmpeg -i in.mov -c:v libx264 -profile:v high -pix_fmt yuv420p -crf 20 -r 30 -vf scale=1920:1080 -c:a aac -b:a 128k -movflags +faststart -t 30 out.mp4`.
6. **Quotas.** At most 10 uploads per experience per day, all kinds together. At most 3 video uploads per experience
   per 30 days.
7. **One experience, one owner.** Only the account that owns the experience on the hub can upload its assets.

---

## 3. Layout rules per asset

### 3.1 Thumbnails, gallery images, ad creatives (16:9)

* They are shown whole, 16:9, from 214 px wide (a small card) up to full screen on the experience page. They
  SHOULD still read at 214×120: one clear subject, high contrast, large shapes.
* Text is allowed but SHOULD be short (5 words at most) and big: at least 1/12 of the image height (90 px at 1080p).
* Keep 5 % of each edge free of text and faces. Cards round their corners at 18 px and the hover outline covers
  the edge.
* The **bottom-right 25 % × 20 %** SHOULD hold nothing important: the card's Play button appears there on hover.

### 3.2 The banner (16:9, cropped on Home)

* On the experience page the banner is shown whole, as the first slide of the carousel.
* In the Home **Continue** hero it is cropped to a wide strip, about 3.5:1, centred vertically. At 1920×1080 only
  the **central band, y = 270…810**, is always visible.
* The experience's name, description and buttons sit over the **left 45 %** of the hero, on a dark gradient.
* **Safe area:** put the key art in the **right 55 % of the central band** (x = 864…1824, y = 270…810). The banner
  MUST NOT contain the experience's name as text: the launcher writes the name itself, and drawn text would
  collide with it.

```
 1920 ┌──────────────────────────────────────────────────────┐ y=0
      │            (cropped away on Home)                     │
      ├───────────────────────┬──────────────────────────────┤ y=270
      │  name / description / │      KEY ART SAFE AREA        │
      │  Play (launcher text) │      x 864 … 1824             │
      ├───────────────────────┴──────────────────────────────┤ y=810
      │            (cropped away on Home)                     │
      └──────────────────────────────────────────────────────┘ y=1080
```

### 3.3 The video

* The video uses the banner's rules (§3.2) while it plays in the Home hero, and the thumbnail rules (§3.1) while it
  replaces a hovered card.
* The **first frame** MUST be a good still: the launcher shows the banner first and fades to the video once it can
  play, so a black or white first frame flashes.
* It SHOULD loop cleanly (the last second close to the first), because it repeats while visible.
* No fades to black longer than 0.5 s, no title cards longer than 2 s, no countdowns or "subscribe" end screens.
* Flashing: no more than 3 flashes per second, and no saturated-red flashes. Seizure-safety rules are enforced in
  review.

### 3.4 The logo (1:1)

* It is shown down to 40×40 px. It MUST stay recognisable at that size: one symbol or one or two letters, not a
  scene.
* The background SHOULD be opaque and fill the square. Rounded corners are applied by the launcher (22 % radius),
  so the image MUST NOT have its own rounded corners or borders.
* Keep the symbol inside the central 80 %.

### 3.5 Item icons (1:1)

* The icon shows the item itself (the hat, the watering can, the coin pile), centred, on a plain or transparent
  background.
* It MUST NOT show a price, a currency symbol, "SALE", "FREE", "x2" or a fake discount. The store shows the real
  price next to it.

---

## 4. Truthfulness: what an asset may promise

Every asset MUST represent the experience as it is now.

1. **Show the real game.** Captures from GDMP or Geometry Dash running your experience, or art that shows what
   players really meet. Concept art of features that are not in the published version MUST NOT be used.
2. **No fake interface.** No fake buttons ("PLAY", "JOIN", "CLAIM"), no fake notifications, no fake player counts,
   no fake ratings, no "#1" or "Top" badges, and nothing that imitates the launcher's own chrome (Sponsored labels,
   the Live dot, the Gems icon in a price context).
3. **No false rewards.** No "free Gems", "free items", "giveaway", "win real money", "codes inside" unless the
   experience really grants exactly that to every player who does the shown thing. Never promise Gems: Gems are
   bought from GDMP only.
4. **Events are dated.** "Event", "Update" or "New" text is allowed only while it is true. Remove it within 7 days
   after the event ends.
5. **Clickbait is rejected:** shocked faces with arrows and circles pointing at nothing, "GONE WRONG", "(NOT
   CLICKBAIT)", fake leaks, and fake collaborations with other creators or companies.

---

## 5. Content rules (all ages)

GDMP is played by children. Every asset MUST be suitable for all ages. An asset MUST NOT contain:

1. Sexual content or nudity, suggestive poses or outfits, or sexual innuendo in text.
2. Realistic violence, blood, gore, injury, self-harm, suicide or weapons aimed at the viewer. Cartoon action as in
   Geometry Dash (spikes, explosions of shapes, a cube breaking apart) is fine.
3. Drugs, alcohol, tobacco, vaping or gambling imagery: casino games, slot machines, loot-box "spin" art, real or
   fake betting odds.
4. Hate: slurs, hate symbols, extremist imagery, or anything that demeans people for who they are.
5. Real people's faces or names without their written permission. That includes streamers and other creators.
   Never show a minor's face.
6. Personal information: real names, addresses, phone numbers, emails, Discord tags, social handles, QR codes, or
   links or URLs of any kind. The only exception is your GDMP display name.
7. Political or religious campaigning, real-world tragedies, or current disasters.
8. Horror that is graphic (jump-scare faces, body horror). Spooky themes without gore are fine.
9. Scams: anything that asks the viewer to leave GDMP, add someone, send items, or log in somewhere.

---

## 6. Rights: what you may use

1. You MUST own or have a licence for everything in the asset: art, fonts, music in the video, sounds, and
   characters.
2. **Geometry Dash:** you may show GDMP or Geometry Dash gameplay of your own experience, which includes Geometry
   Dash's in-game art as rendered by the game. You MUST NOT use RobTop Games' logo or the "Geometry Dash" wordmark,
   nor present the experience as made, endorsed or sponsored by RobTop Games.
3. **GDMP's brand:** you MUST NOT use the GDMP logo or wordmark, or claim to be official, "Staff" or "Partner". GDMP's
   own experiences are the only exception.
4. No other games', films' or brands' characters, logos or names, unless you hold a licence and can show it on
   request.
5. The music in the video MUST be music you have the rights to. Even though the launcher plays the video muted, the
   file keeps its audio.

---

## 7. The automatic logo

When an experience has **no logo**, GDMP makes one for you:

1. The next time **you** (the owner) play or test the experience with GDMP, after about 20 seconds of real gameplay
   (not a loading screen, not paused), GDMP renders one frame of the game, crops its
   centre to a square, scales it to 512×512 and uploads it as your **automatic logo**.
2. It goes through the same review as an uploaded logo. It is marked "Automatic" in the Creator Hub.
3. Uploading your own logo replaces it. Deleting your logo brings the automatic one back on your next play, and you
   can turn the automatic logo off for the experience in the Creator Hub.
4. Until a logo is approved, the launcher shows the experience's initial on its colour, as today.

---

## 8. Review

1. A new or changed asset is **Pending** until GDMP staff review it. Only you see it, in the Creator Hub, with the
   label "Pending review". Everyone else keeps seeing the last approved version, or nothing yet.
2. Review checks sections 3 to 6. The decision is **Approved**, or **Rejected** with the rule number that was
   broken (for example "§4.3 false reward").
3. You can fix a rejected asset and upload it again. Every new upload is reviewed again.
4. An approved asset can still be removed later if it turns out to break these rules (reports, a changed game,
   event text left up). You are told which rule, the same way.
5. **Repeated or serious violations:**
   * a third rejection for the same rule within 30 days pauses uploads for the experience for 7 days;
   * sexual content, hate, scams or personal information get the asset removed at once and may lead to an account
     suspension;
   * ads using a removed asset are stopped. Gems already spent on impressions are not refunded; the unspent budget
     returns to your wallet.

---

## 9. Thumbnail testing

* With **2 or more active thumbnails**, GDMP splits the impressions evenly between them at first. Every hour it
  moves impressions towards the thumbnails with the better **qualified play-through rate** (the share of people who
  saw a thumbnail and then played at least 60 seconds).
* The Creator Hub shows, for each thumbnail: impressions, clicks, qualified plays, the qualified play-through rate,
  average playtime, and which one is currently winning.
* All thumbnails in a test MUST follow these guidelines on their own. A test MUST NOT use one honest thumbnail and
  one misleading one.

---

## 10. Ads

Ad creatives follow every rule above, plus:

1. The launcher always marks an ad "Sponsored". The creative MUST NOT hide, imitate or contradict that label.
2. The ad MUST lead to the experience it shows.
3. The ad MUST NOT target or mention another experience or creator ("better than X", "X is dead").
4. Seasonal or event ads MUST end (campaign end date) no later than 7 days after the event.

---

## 11. Checklist before you upload

- [ ] Right ratio and at least the minimum size, sRGB, not upscaled.
- [ ] The banner has its key art in the right 55 % of the central band and no title text.
- [ ] Thumbnails read at 214 px wide, with no important content in the Play-button corner.
- [ ] The logo reads at 40 px and has no rounded corners of its own.
- [ ] The video is 5–30 s MP4 H.264, 16:9, has a good first frame, loops, and makes sense with no sound.
- [ ] Everything shown is in the published game today.
- [ ] No fake buttons, counts, rewards or "free Gems"; no links or handles; no RobTop / GDMP logos.
- [ ] You own or licensed every piece: art, fonts, music.
