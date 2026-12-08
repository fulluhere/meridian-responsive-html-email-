# Meridian Retail Works — Responsive HTML Email

A table-based, responsive HTML newsletter created from the supplied SkillNexa assignment materials and design references.

## Project contents

- `newsletter.html` — completed newsletter markup.
- `ASSETS/` — supplied Meridian logo, warehouse banner and three capability illustrations.
- `CTA_PAGES/capabilities.html` — local destination for the “Explore capabilities” CTA.
- `CTA_PAGES/project_checklist.html` — local destination for the “View project checklist” CTA.
- `previews/` — reserved for actual browser screenshots at 375px, 600px and 1440px.
- `Responsive_Test_Log.csv` — test record. Results are not marked PASS unless actually verified.

## Run locally

1. Download or clone this repository.
2. Keep `newsletter.html`, `ASSETS/` and `CTA_PAGES/` in the same directory structure.
3. Open `newsletter.html` in a browser.
4. Select either CTA to open its local destination page.

The email uses relative image paths and relative CTA links for local preview. Do not move the HTML file away from the `ASSETS/` and `CTA_PAGES/` folders.

## Implementation

- Nested HTML tables with `role="presentation"` for the email layout.
- Essential typography, spacing, colors, alignment and button styles are inline.
- A small internal media-query block adjusts the fluid container on narrow screens.
- No external CSS, CSS Grid or JavaScript.
- Images include meaningful alternative text.
- Newsletter content follows the supplied copy and order.
- The outer background, newsletter background, brand colors, type sizes and 600px maximum width follow `BRAND_AND_CONTENT_SPEC.txt`.

## Before real email distribution

The current relative paths are intended only for local preview. Before sending through an email platform:

1. Upload each image in `ASSETS/` to an authorized, publicly reachable HTTPS image host or the email platform's asset manager.
2. Replace each `ASSETS/...` image `src` with its corresponding absolute HTTPS image URL.
3. Replace `CTA_PAGES/capabilities.html` and `CTA_PAGES/project_checklist.html` in the two CTA `href` attributes with the approved absolute HTTPS destination URLs.
4. Confirm that the final hosted images and destination pages are accessible to recipients.
5. Send test messages through the intended email platform and inspect Gmail, Outlook and Apple Mail.

No email has been sent. No production HTTPS image or CTA URLs were supplied, so local relative paths have intentionally been retained.

## Compatibility notes

Email-client CSS support varies. This implementation favors nested tables, inline CSS, explicit image dimensions and simple button markup. The browser layout alone does not establish Gmail, Outlook or Apple Mail compatibility. Those clients must be tested using actual test messages before production use.

## Test status

See `Responsive_Test_Log.csv`. Do not treat missing screenshots or untested email clients as successful tests.
