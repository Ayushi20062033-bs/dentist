# Dantta — Multi-Speciality Dental Clinic Website

An ultra-premium single-page website for Dantta Dental Clinic, Cooperative Colony, Bokaro Steel City.

## ⚠️ Before you publish — please fill in:
1. **Phone number** — I couldn't find a public phone number for Dantta in search results. Search for `+91XXXXXXXXXX` in `index.html` (top bar and hero were switched to link to the new Booking section instead — but the location section still shows "Add your clinic number here", and you'll want a real `tel:` link on the final CTA button too).
2. **Hours/Sunday** — I used Monday–Saturday, 10:30 AM – 8:00 PM (the clinic-reported schedule). The booking system below treats Sunday as closed — adjust if that's wrong.
3. **Doctor details** — Dr. Kunal Banerjee's info (BDS, 12+ years, Hospital Administration diploma) came from public directory listings — confirm these are current.

## What's new in this version

### Booking section
A "Book Your Slot" section with a 7-day date picker and a live time-slot grid (10:30 AM–8:00 PM, 45-min slots). Clicking an open slot reveals a short name/phone form; confirming reserves it and shows it as booked.

**Important limitation, please read:** this is a static site (GitHub Pages has no server/database), so the booking system works by saving reservations in the visitor's own browser (`localStorage`). It looks and behaves like a real system, and demo slots are pre-filled so the grid never looks empty — but bookings **do not sync across visitors or devices**. Two people could both "book" the same slot without seeing each other's reservation, and you (the clinic) won't get notified anywhere.

**This is fine for a visual/UX preview, but before relying on it for real appointments, you have two options:**
- **Simple:** treat it as a "request a slot" form — patients pick a time, and it's understood the clinic will call to confirm (there's already a footnote on the site saying this).
- **Real system:** connect it to a free backend so bookings actually save centrally and you get notified — e.g. a Google Form + Sheet, or a free tier of a service like Firebase. Send me your preference and I can wire either one in.

### Clinic visuals
The hero background, the About section image, and two of the four "Inside Dantta" tiles now use real dental-clinic photography — free-license photos from Unsplash (Unsplash License: free for commercial use, no attribution required), not photos of your actual clinic. They're there to make the site feel premium until real photos are ready. The remaining two "Inside Dantta" tiles (Sterile & Safe, Patient-First Care) stay as line-art icons, since no suitable free photo without other clinics' branding or identifiable strangers was available for those.
**Please send real photos of Dantta (interior, equipment, waiting area, and — if he's comfortable — Dr. Banerjee) as soon as you can**, and I'll swap every one of these in at full quality. Until then, don't present the current images as photos of your clinic to patients.

## Navigation
The top bar now has a full nav menu (About, Services, Doctor, Clinic, Book Slot, Visit) that smooth-scrolls to each section, plus a hamburger menu on mobile.


- Palette: deep charcoal-navy with teal and muted gold accents.
- Typography: Fraunces (serif, editorial) for headings, Manrope for body.
- Hero: animated gradient "aura" blobs, a glowing rotating ring around a line-art tooth icon, floating teal sparkle particles across the page, scroll-triggered fade-ups throughout.

## Deploy to GitHub Pages
1. Create a new repository (e.g. `dantta-dental-site`).
2. Upload `index.html` to the repo root.
3. Go to **Settings → Pages** → Source: `Deploy from a branch`, branch `main`, folder `/ (root)` → **Save**.
4. Live URL: `https://<your-username>.github.io/dantta-dental-site/` — opens on any phone browser.

## Editing
Colors are CSS variables at the top of the `<style>` block (`--teal`, `--gold`, `--night`, etc.). Booking slot times are in the `SLOT_TIMES` array near the bottom of the file.
