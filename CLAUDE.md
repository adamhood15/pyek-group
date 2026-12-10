# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

Email marketing assets for PYEK Group's water park brands. The user will prompt you to find a wrike ticket. You will go into that wrike ticket, and pull the necessary information from that ticket. You then will create an HTML email following best practices, test that email on email on acid, create a campaign in mailchimp, upload the email to that campaign, then send a test to the user. Once approved, you will send to the secondary review team, and once that is approved the user will schedule the email.

## Use the Existing Tooling — Do Not Reinvent

This repo already has wrappers and scripts for every recurring step. Use them; do not write ad-hoc scripts, one-off venvs, or alternate pipelines for the same job. If a tool lacks something, extend it in place (and update its README) rather than working around it.

| Job | Use |
|-----|-----|
| Read/slice/export PSDs, compress PNGs | `./psd` (`setup`, `layers`, `render`, `slice`, `trim`, `compress`, `check`); see `workflow-automations/psd-export/README.md` |
| Email on Acid testing | `./eoa` |
| Mailchimp draft deploy and test sends | `node workflow-automations/scripts/deploy-mailchimp.mjs` |
| AWS (S3) uploads, listing, verification | The `aws` CLI (e.g. `aws s3 cp file s3://bucket/key --content-type image/png`). Always use the CLI, never the AWS MCP connector (its sign-in expires). |
| Wrike, Mailchimp | The connected MCP tools |

If `./psd` reports the venv is missing, run `./psd setup` (pre-approved; it only installs `workflow-automations/psd-export/requirements.txt` into the git-ignored `.venv`). Follow the Email Image Export steps below using `./psd`.

## Installing Software

Always ask the user before installing anything (pip/npm/brew packages, virtual environments, CLI tools, fonts, etc.). Say what you want to install and why, then wait for approval. This applies even when the install targets a throwaway venv or the scratchpad.

---

# Email Image Export

When I upload an email PSD and ask for images, slice and export them as follows.

## 1. Identify the images
- **Hero:** the area above the fold, from the top of the artboard down.
- **Body images:** any photos, graphics, or illustrated sections inside the email body.
- Leave out anything that will be live text or coded in HTML (copy, buttons, footer, solid color blocks) unless I say otherwise.

## 2. Slice
- A hero or body section can be split into **multiple slices** when that makes sense: at natural breaks (for example a logo strip above a photo), to keep files under the size limit, or where coded content will sit between parts.
- Slices must stack seamlessly with no gaps or overlaps.
- If a section transitions into the body with a shaped divider (a wave, curve, angled edge, banner, torn edge, etc.), the slice ends at the **lowest point of that divider**. Crop flush to it: the final pixel row of the slice must contain the lowest visible pixel of the divider, with no empty transparent rows below it. Verify by measuring the lowest row where alpha is above 0 and confirming it is the last row of the exported file.

## 3. Handle dividers and transparency
- Hide the body color layer and any body content overlapping the slice.
- Make everything **below or outside the divider's edge transparent**, meaning any area where the body color would normally show. Keep the divider itself and the image.
- Never export a background image showing through where the body color belongs. We set that color in code.

## 4. Export
- Export as PNG with transparency preserved.
- **Maximum width is 600 px.** Scale wider images down proportionally, and resize before compressing.
- Name the files in top-to-bottom order:
  - Hero slices: `1-hero.png`, `2-hero.png`, and so on
  - Body images: `1-image.png`, `2-image.png`, and so on
- If the PSD has multiple emails (artboards), put each email's files in a folder named after its artboard.

## 5. Compress
- Each file must be **under 250 KB**.
- Use pngquant with **no dithering** (`--nofs`). Lower the color count step by step (256 → 128 → 112 → 96) until the file fits, then run oxipng for lossless savings.
- Use the highest color count that fits. Check skies and gradients for banding. If a file still won't fit cleanly, split it into more slices instead of degrading quality.

## 6. Deliver
- Zip everything into one downloadable file.
- Give a short summary listing each file with its dimensions, file size, and color count.
- Flag any issues, such as identical images across artboards, an unclear divider or slice point, or layers that didn't render correctly.
- **NEVER keep image folders inside email campaign folders** (no `{BRAND}-{YY}-{###}-images/` or similar anywhere under `{YEAR}/`). Images are hosted on S3, which is the single source of truth. Do all exports, renders, and compression in the scratchpad directory, upload from there, and leave only `index.html` and `campaign.json` in each variant folder.

## AWS Image Upload
Always use the `aws` CLI (not the AWS MCP connector) to find the appropriate file, and create an object to house the images for that email. If the email is for CBV then you should go to the cowabunga-vegas object, TTH is typhoon-texas -> houston and TTA is typhoon-texas -> austin. The name of the object you create should follow the same rules of the job code you found in Wrike or provided to you by the user. Once you upload all images, check to make sure all images return 200 code.

## Email Creation Cadence

Follow these steps, in order, for every new email. Do not skip ahead or run a later step before the user approves the previous one.

1. **Build** the email in HTML.
2. **Test in Email on Acid** (`./eoa {name-fragment}`) and visually review the screenshots (Gmail, Yahoo, Apple, Outlook, light and dark mode). Verify there are no issues.
3. **Retest if needed**, up to 3 times per email. If issues remain after 3 tests, stop and flag the user to investigate.
4. **After the user approves the Email on Acid tests**, create the Mailchimp campaign in draft mode and send a test to the **Development team** (`--test`: the adamhood email addresses).
5. **After the user approves the Development team test**, send a test to the **Brand Team** (`--test-approved`: Connor and Natalia). When the user tells you to send the Brand Team test, also update that email's Wrike ticket status to **"Ready for Brand Approval"** (workflow "Email Development (Account)", status id `w:stg:207707870`, via `search_workflows` / `update_items` with `customStatus`). Do this only after the Brand Team test sends successfully, and only for the tickets whose tests were sent. Do not change any other Wrike status, and do not add comments, unless the user asks.
6. **After the Brand Team approves**, the user schedules the campaign in Mailchimp. Never schedule or send a live campaign.

---

## Email on Acid Testing

**Review every screenshot, not a sample.** After each run, review the screenshots for every email client type (Gmail web and app, Yahoo, Apple Mail, iPhone, Outlook desktop including the 125% DPI versions, Outlook.com and Microsoft 365, each in light and dark mode) and confirm the email renders consistently across them. Check that live text, prices, buttons, image spacing, body and footer widths, and vertical alignment inside boxes look the same everywhere, and look for stray lines or gaps between rows. Make contact sheets that tile the same region from all screenshots so differences stand out. Fix any inconsistency before asking for approval, and in your report list what you checked and any differences you could not fix (for example Outlook's automatic dark-mode color changes).

Before an email is deployed, run `./eoa {name-fragment}` from the repo root (e.g. `./eoa 078` tests every email whose filename contains "078"; a full file path also works). Other commands: `./eoa auth` (check credentials), `./eoa clients` (list client IDs). Extra flags pass through: `--image-blocking`, `--clients gmail,outlook` (groups or IDs), `--sandbox`. **Never delete tests from Email on Acid.** Tests must always stay in the Email on Acid account (the wrapper no longer deletes them; never call the EOA delete endpoint by any other means). Only the local screenshots in `.eoa-results/` are deleted after approval. By default each run covers all Gmail, Apple, Outlook and Yahoo clients. The wrapper calls `workflow-automations/email-on-acid/eoa.mjs`; credentials live in the git-ignored `workflow-automations/email-on-acid/.env`. Results (report.md plus per-client PNGs) land in `.eoa-results/{email-name}/`; read those to review rendering. Tests are auto-named "{Campaign} - {BRAND} - {Variant}" from the filename (override with `--name`). Run at most 3 tests per email before flagging the user for review; batch fixes between runs. Once the user approves an email's Email on Acid screenshots, delete that email's results folder by its exact name with `rm -rf .eoa-results/{email-name}` (e.g. `rm -rf .eoa-results/Bay-Closure-Announcement-CBV`). Never use a wildcard such as `.eoa-results/*/`; Claude Code's safety check blocks it. Do not leave approved screenshots in the repo. **Retest only the affected clients to save credits.** When a fix targets problems seen in specific clients, run the retest with `--clients` limited to those clients or their group (e.g. `./eoa TTH-26-080-Spotify-Wrapped --clients outlook`; use `./eoa clients` for IDs) instead of the full client set. Run a full-client test again only for a final check or when the change affects every client. **Mind the Email on Acid API rate limit (HTTP 429).** Run tests for multiple emails one at a time, never in parallel, and leave a pause between runs; parallel runs trip the limit while screenshots download. Never poll aggressively or loop retries tightly. If a run fails with a 429, the test was still created and counts toward the 3-test limit, so do not start a new one. Wait a few minutes, then re-download that existing test with `node workflow-automations/email-on-acid/eoa.mjs fetch {test-id} {email.html}` (the test ID is in the run output), one test at a time. **Known quirk: Email on Acid caches images by URL.** If you re-upload an image to S3 under the same filename, later EOA runs (especially the Gmail screenshots) can keep showing the old version even though S3 is correct. Do not burn EOA tests, rename files, or keep re-uploading chasing this: confirm the S3 object is updated (200 and the expected size), treat the stale EOA image as a cache artifact, and flag it to the user; they verify the real images in the Mailchimp test send. See `workflow-automations/email-on-acid/README.md`.

---

## Mailchimp Draft Deployment

Emails are deployed to Mailchimp as unsent drafts with `node workflow-automations/scripts/deploy-mailchimp.mjs {campaign-dir}` (or the "Build Mailchimp Campaign" GitHub workflow). Campaign folders follow `{YEAR}/{BRAND}/{BRAND}-{YY}-{###}-{Campaign}/{variant}/` with `index.html` and `campaign.json`. Never schedule or send a live campaign. The sender is always one of these `from_name` / `from_email` pairs (the script enforces this): Cowabunga Vegas / donotreply@cowabungavegas.com, Typhoon Texas Austin / doublet@typhoontexas.com, Typhoon Texas Houston / doublet@typhoontexas.com, Daytona Lagoon / lagoonclub@updates.daytonalagoon.com. Test sends are always two-stage and only when the user explicitly asks: `--test` goes to the internal group, the Development team (adamhood3700@gmail.com, adamhood3700@yahoo.com, adam.hood@pyek.com); `--test-approved` goes to the approval group, the Brand Team (connor.arndt@pyek.com, connor.pyek@gmail.com, connor.pyek@yahoo.com, natalia.castro@pyek.com) and only after the internal round is approved. Recipient lists live in `workflow-automations/scripts/test-recipients.mjs`. Typhoon Texas campaigns (audience `TT`, shared by Houston and Austin) set `park` in `campaign.json`; the group targeting comes from the verified park mapping in `workflow-automations/scripts/tt-park-interests.mjs`, which must be filled in (category and interest IDs from Mailchimp) before any TT deployment will run. Email on Acid tests are named from each `campaign.json` `test_name`. See `workflow-automations/MAILCHIMP_GITHUB_INTEGRATION.md`.

---

## File Organization

```
{YEAR}/
  {BRAND}/
    {BRAND}-{YY}-{###}-{Campaign-Name}-{Mon}{YY}.html
```

**Active brands:**
| Code | Property |
|------|----------|
| CBV | Cowabunga Bay & Canyon (Las Vegas) |
| TTA | Typhoon Texas Austin |
| TTH | Typhoon Texas Houston |
| CBC | Cowabunga Bay Canyon (separate) |
| CBB | Cowabunga Bay Bay (separate) |
| SWI | Swimply (or similar) |

**S3 image buckets:**
- TTA/TTH: `typhoon-texas.s3.us-east-1.amazonaws.com/austin/` or `/houston/`
- CBV: `cowabunga-vegas.s3.us-east-1.amazonaws.com/bay-and-canyon/`
- Per-campaign image folders: `{bucket path}/2026/{BRAND}-{YY}-{###}-Offseason-Emails/{Theme}/{Email-Folder}/`. Examples: CBV winner `.../CBV-26-078-Offseason-Emails/Halloween/Costume-Contest-Winner/` and loser `.../Costume-Contest-Results/`; TTA winner `austin/2026/TTA-26-072-Offseason-Emails/Halloween/Costume-Contest-Results-Winner/` and loser `.../Costume-Contest-Results/`. Images are named `1-hero`, `2-hero`, `3-text` (plus `bat.png` where an inline emoji image is needed). Always confirm the folder name with the user and check the image URLs return 200 before testing.
- Live links: CBV `https://cowabungavegas.com/canyon/buy-tickets/`; TTA `https://typhoontexas.com/austin/buy-tickets/` (append `?promo=CODE` for promo emails).

---

## email.json Structure

Each `Email_N` object contains:
- `email_name` — campaign slug
- `email_folder` — destination path (e.g. `/2026/TTH/`)
- `html_file_name` — output filename
- `reference_file` — source HTML to copy structure from
- `html_title_tag` — `<title>` content
- `images` — `image_1..N` with `src` and `alt`
- `button` or `button_1`/`button_2` — `text`, `url`, `utm_campaign`, optional color overrides
- `copy` — `paragraph_1`, `paragraph_2`, etc.

CBV emails use dual buttons (`button_1` / `button_2`); TTA/TTH use a single `button`.

---

## HTML Email Rules

- Table-based layout — do not convert to div/flex/grid
- All CSS must be inline — do not add external stylesheets
- No JavaScript
- VML fallback buttons for Outlook must be preserved
- Always capitalize the word "Summer" in all email copy, subject lines, preview text, and alt text (e.g. "best Summer ever", "Get the most out of Summer")
- Footers: keep each brand's standard footer as-is. The only change allowed is adding a terms and conditions sentence when an email needs one.
- Button sizes must be identical across every email in a set (same width, height, border and font size for all buttons, all brands), and the two buttons within an email must match each other
- Always capitalize "Season Pass" (both words) in all email copy, subject lines, preview text, and alt text (e.g. "Lock in a Season Pass today")
- Live text copy: do not force line breaks (`<br>`) unless necessary. Text does not need to wrap on the same lines as the reference images; copy must reflow responsively across screen sizes
- Mailchimp merge tags (`*|MC_PREVIEW_TEXT|*`, `*|EMAIL|*`, etc.) must be preserved
- UTM params: always append `utm_source=mailchimp&utm_medium=email&utm_campaign={value}`; use `?` if no existing params, `&` if params already present. Per Google Analytics 4 conventions, `utm_source` is the platform sending the traffic (`mailchimp`) and `utm_medium` is the channel (`email`, which GA4 groups into its Email channel); never use `email` as the source. Keep all UTM values lowercase except the `utm_campaign` job-code name, which stays consistent across every link in the email. Every `utm_campaign` value must end with the 3-letter month abbreviation followed by the 2-digit year of the send month (e.g. `TTH-26-068-Payment-Plans-Dec26`, `CBV-26-078-Costume-Contest-Oct26`)
- DTL (Daytona Lagoon) button hover: every button inverts its two colors on hover. A button always uses exactly two colors (color A and color B). The background and border may both be the same color or may be opposite colors, so do not assume they match. On hover, swap every color: whatever was color A becomes color B and whatever was color B becomes color A, on the background, the border and the text. Examples: yellow background and border with pink text becomes a pink background and border with yellow text; a yellow background with a pink border and pink text becomes a pink background with a yellow border and yellow text. Scope the rule to the button anchor only, as `a.cta:hover{background-color:{old text color}!important;color:{old background color}!important;border:4px solid {old border color's counterpart}!important;transition:.3s}`, where the hover border is whichever of the two colors the border was not. Never apply a hover effect to images that are wrapped in links
- Always follow email development best practices when building out the emails.
- If text can be live HTML text, make it live text. Only keep text as an image when an image element sits behind it as a background or extremely close to it.
- All yellow text in an email is bold (`font-weight:700`) so it is consistent.

### Promotion schema markup (Yahoo / Schema.org)
- For emails with a real, time-bound promotion (sale, discount, promo code, BOGO, free upgrade, with an end date and landing page), add a `<script type="application/ld+json">` block with `@type: Coupon` to the `<head>` after `<title>`. Skip it for announcements, events, closures, and emails without an offer; ask the user if unsure.
- Required fields: `description`, `url` (the button link, with UTM params), `validThrough` (ISO 8601), `seller.name`. Optional: `validFrom`, `promoCode`, `image.url` (https S3 image already in the email), `broker.name`. Dates must match the Wrike ticket and email copy.
- Always use https URLs. No registration is needed. Validate that the JSON parses before testing, and check Mailchimp keeps the script on the first draft that uses it. In your summary, tell the user schema was added and which dates were used.
- Full notes, template, and the step-by-step plan are in `workflow-automations/SCHEMA_MARKUP.md`. Read it before adding schema.

### Outlook 125% DPI fixes (Outlook 2016/2019 at 125% in Email on Acid: `outlook16_win10_125`, `outlook19_125`)
Recurring problems: (1) the body renders wider (750px) than the footer (600px), and (2) a thin dark line appears between two body rows (e.g. under a paragraph, above the next image). Causes and fixes applied (first used on TTH-26-068 / TTA-26-064 December; confirm in the next EOA run, since the 125% screenshots were still showing the issue after the first two fixes below on the last test):
- Outlook scales images by 125% but not fixed-px tables, so the body grows while the footer stays 600. Make the footer tables `width="100%"` (not `width="600"`) so they track the body, and give every body `<img>` explicit `width` AND `height` attributes.
- Use the standard DPI block, not the `<noscript>` variant: `<!--[if gte mso 9]><xml><o:OfficeDocumentSettings><o:AllowPNG/><o:PixelsPerInch>96</o:PixelsPerInch></o:OfficeDocumentSettings></xml><![endif]--> `.
- The hairline comes from fractional row heights at 125% showing the `#444444` page background that the `gte mso 16` rule sets. Keep body paddings, line-heights and heights in multiples of 4px (24, 36, 40, 128, not 25, 35, 38, 130), put `bgcolor="#3a83ca"` (the body color) on the body table and every body `<td>` in addition to `background-color` in style, and never leave two `style` attributes on one `<td>` (the second is ignored, which drops the background).
---

