# Nena's Cazuelas: demo site

Demo website concept for **Nena's Cazuelas**, 111 Luther Dr, Georgetown, TX 78628, (512) 819-0222. Coastal Mexican restaurant and bar run by Misael and Ariadna ("Nena") Jaimes since 2019. Online today it's only a Beacons link-in-bio page and Uber Eats.

Plain HTML, CSS and JS, no build step. Preview with `python3 -m http.server` and open http://localhost:8000.

## Built in
- **Live open/closed status** and today highlighted in the hours table, computed in Georgetown (Central) time. The owner edits one file: `data/hours.json` (holidays and a banner message go there too).
- **Motion:** staggered scroll reveals and count-up numbers, all switched off under `prefers-reduced-motion`.
- **Accessibility:** semantic landmarks, skip link, keyboard menu (Escape closes), labelled form with inline errors, AA contrast. axe-core scan: 0 violations on desktop and mobile.
- **Security:** strict Content-Security-Policy (no inline script/style, no third-party hosts), self-hosted fonts, headers in `_headers` (Netlify/Cloudflare) and `vercel.json`. Forms have a honeypot and client-side checks; they are demo-only and send nothing. Wire to a real endpoint and validate on the server before launch.
- **Images:** optimized WebP photos from the public Google Maps listing (contributor shots). Swap for the owner's own photos or get permission before launch.

## Pain points it answers
- Reviews mention 45-minute waits and slow service: a **"Skip the wait" guide** to quieter times, plus ordering ahead.
- The only way to order ahead is Uber Eats, which takes a cut: a **direct pickup order form** ("no app fees").
- No menu of their own: menu with real dishes and current Uber Eats prices.
- The story (27 years cooking in Chicago, not Tex-Mex) is buried in a 2020 news article: an **Our story** section.

## Look
Gloock (display serif) + Onest (text). Deep sea teal, coral and sea-glass, for a coastal kitchen.

## To confirm (marked * on the site)
- Wait-time numbers are estimates from review comments.
- Prices are Uber Eats prices (Dec 2026); in-house prices are likely lower. Bar and seafood soup prices unknown.
- Hours from the Google listing; Uber Eats shows different hours (7 AM–8:30 PM).
