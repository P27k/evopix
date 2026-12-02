# EVOPIX website: README

`evopix.html` is a complete, self-contained site (HTML + CSS + vanilla JavaScript, no frameworks).
Pages are views switched by the URL hash: `#home`, `#work`, `#case-<project-id>`, `#services`, `#svc-<service-id>`, `#about`, `#contact`. Unknown hashes show the 404 view.

Fonts: Helvetica Neue / Helvetica, with Aptos, Aptos Display and Aptos Mono. They render when installed on the visitor's device (Helvetica on Apple devices, Aptos on current Windows and Microsoft 365). Otherwise Arial is used. To guarantee the exact typeface everywhere, add licensed web-font files and `@font-face` rules.

## 1. Preview locally
Open `evopix.html` in a browser, or run `python3 -m http.server 8000` in the folder and visit http://localhost:8000/evopix.html.

## 2. Edit content (all in the `<script>` block, in the order listed)
1. `CONFIG`: email, phone, WhatsApp number, founder name, founder photo path, form endpoint, analytics switch.
2. `PROJECTS`: one object per project.
3. `SERVICES` and `SECONDARY`: services, deliverables and delivery labels.
4. `PROCESS`, `VALUES`, `PROJECT_TYPES`, `BUDGETS`, `TIMELINES`.

## 3. Replace images and videos
- Cover: set `cover: { src: "assets/images/sora-cover.jpg", alt: "..." }`. If the file is missing, the art-directed placeholder remains visible.
- Gallery: add `src` (and `alt`) to a `gallery` item. For video use `kind: "video", src: "assets/videos/reveal.mp4", poster: "..."`.
- Aspect ratios supported: `16:9`, `3:2`, `4:5`, `1:1`, `9:16`.
- Founder photo: `CONFIG.founderPhoto = "assets/images/founder.jpg"` (4:5).
- Hosted video embeds (YouTube, Vimeo) can be added as an `<iframe>` in `galleryItem()` once the site runs on your own domain.

## 4. Add a portfolio project
Copy any object in `PROJECTS` and change `id` (used in the URL), `n`, `title`, `cats` (must match names in `FILTERS`), `label`, `type` (`Client Work`, `Concept Project` or `Self-Initiated`), `aspect`, the text fields, `deliverables` and `gallery`. Set `art` to one of `sora`, `lumen`, `terra`, `ritual`, `fieldnote`, `meridian` until you have a real cover image. Do not label concept work as client work.

## 5. Edit services and delivery labels
Each deliverable is a string (shown as direct work) or `{ t: "Text", m: "partner" }`. Modes: `direct`, `collab`, `partner`. The labels shipped in `SECONDARY` and a few primary items are suggestions. Confirm them against what EVOPIX actually delivers.

## 6. Connect the enquiry form
`CONFIG.formEndpoint` is empty, so the form validates, then shows a "not sent" screen with a prefilled WhatsApp message and copyable email text. To send data, set the endpoint to your service (Formspree, Getform, a serverless function or a CRM webhook). The form POSTs JSON:
`{ name, email, company, website, projectType, services[], budget, timeline, message, contactMethod }`.
Do not put API secrets in this file. Keep them on the server side of your endpoint.

## 7. Analytics
`track(name, params)` is called for: `project_view`, `project_click`, `cta_*`, `whatsapp_click`, `form_submit`, `filter_used`, `campaign_visit` (when the URL has `?utm_source=...`, e.g. from a QR code). It does nothing until you set `CONFIG.analytics.enabled = true` and add your own provider snippet (for example Google Tag Manager or Plausible) to the page head. Create QR codes that point to `https://evopix.in/?utm_source=qr-<campaign>`.

## 8. Split into separate files (optional)
- Move the contents of `<style>` to `css/styles.css`.
- Move the `PROJECTS` array to `js/projects.js` and the rest of the `<script>` to `js/main.js`.
- Link them in the `<head>`: `<link rel="stylesheet" href="css/styles.css">`, then `<script src="js/projects.js" defer></script>` before `<script src="js/main.js" defer></script>`.
- Rename the file to `index.html` and add the head block below.

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>EVOPIX | Independent Creative Agency for Branding, Design and Campaigns</title>
  <meta name="description" content="EVOPIX is an independent creative agency offering branding, graphic design, advertising creative, packaging, video and motion, social content and UI/UX design.">
  <link rel="canonical" href="https://evopix.in/">
  <meta property="og:title" content="EVOPIX | Your Vision. Evolved.">
  <meta property="og:description" content="Branding, design and creative communication that turn ideas into meaningful brand experiences.">
  <meta property="og:type" content="website">
  <meta property="og:url" content="https://evopix.in/">
  <meta property="og:image" content="https://evopix.in/assets/images/og.jpg">
  <link rel="icon" href="assets/icons/favicon.svg" type="image/svg+xml">
</head>
```
Because views are switched by hash, search engines see one page. If you want each section indexed separately, copy the file into `work.html`, `services.html`, `about.html`, `contact.html` and set the default hash (`location.hash`) at the top of each.

## 9. Sitemap and robots.txt
`robots.txt`:
```
User-agent: *
Allow: /
Sitemap: https://evopix.in/sitemap.xml
```
`sitemap.xml`: list `https://evopix.in/`, plus each separate page if you split it.

## 10. Publish on evopix.in
Any static host works (Cloudflare Pages, Netlify, GitHub Pages, or your domain host's file manager). Upload `index.html` and the `assets` folder, add `evopix.in` as a custom domain in the host's settings, then point the domain's DNS records as the host instructs. HTTPS is issued automatically by these hosts.

## Before launch checklist
- Replace concept projects with real work as it becomes available, or keep them labelled as concept.
- Confirm delivery labels, email, phone and WhatsApp number.
- Connect the form endpoint and send a test enquiry.
- Add a real founder photograph.
