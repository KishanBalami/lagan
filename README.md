# Lagan (लगन) — Kundali-First Dating MVP

> **कुन्डलि जुराउने झन्झट नै परेन।**  
> A zero-dependency, single-file interactive MVP ready to share with anyone on desktop or mobile.

## What's Included
- `index.html` — Complete standalone web app (no external CDNs, works offline and in WhatsApp/Instagram browsers)
  - Built-in **Light & Dark theme toggle** (saved in `localStorage`)
  - Deterministic **Ashta Koota (36-Guna)** engine with Dosha **Parihar** (Nadi & Bhakoot) rules
  - **Lahiri / Drik Ganita** vs. **Surya Siddhanta** cross-check
  - **North Indian diamond Kundali SVG** charts
  - **Viral Share Links**: Every Check-2-Charts comparison generates a direct `#milan?...` link & 1-click **WhatsApp Share** button
  - **Printable Family-Ready Milan Sheet** (PDF / Copy text)
  - **Early Access Waitlist Modal** (ready to connect to Formspree or Google Forms)

## Fastest Ways to Get a Public Shareable Link (Free)

### Option A: Netlify Drop (30 seconds, zero account setup needed to try)
1. Go to `https://app.netlify.com/drop`
2. Drag and drop the `lagan/` folder (or just `index.html`)
3. Copy the live `https://....netlify.app` link and share it on WhatsApp / Instagram / LinkedIn!

### Option B: GitHub Pages (Best for updates & free custom domain)
1. Create a public repo named `lagan`
2. Push `index.html` to the `main` branch
3. Go to **Settings → Pages → Deploy from branch (`main` / root)**
4. Share `https://<your-username>.github.io/lagan/`

### Option C: Send Directly
Because `index.html` has zero external dependencies, anyone can open the file directly in Chrome/Safari on their phone or laptop.

## Collect Real Early-Access Waitlist Signups (1 minute)
By default, waitlist entries save locally in the browser (`localStorage`). To receive real signups in your inbox/spreadsheet:
1. Create a free form on **Formspree** (`formspree.io`) or a Google Apps Script Web App
2. Open `index.html` and paste the endpoint URL on line:
   ```js
   const WAITLIST_ENDPOINT = 'https://formspree.io/f/your-form-id';
   ```
3. Re-upload `index.html`

## Production Roadmap (After Waitlist Validation)
1. Replace client-side demo ephemeris (`Jean Meeus` solar/lunar + Keplerian planets) with **Swiss Ephemeris (`pyswisseph`)** on a FastAPI/Python backend
2. Add certified **Nepali Patro BS ↔ AD** date conversion table
3. Encrypt raw birth details separately from public profile tables; compute Guna scores strictly server-side
4. Replace synthetic AI briefs with an LLM call fed the structured chart JSON (zero math hallucinations)
5. Add verified human *Jyotishi* consultation booking for borderline matches (monetization + parent trust)
