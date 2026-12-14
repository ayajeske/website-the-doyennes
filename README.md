# The Doyennes | website

Static homepage for **The Doyennes**, a community of women and families who give and invest together for a better world for their children. 
Founder: Hanna Sluijsmans - Lange.

The site follows **Website Design – The Doyennes – version 1.4** (14 December 2026). 

## What's on the page

Hero slider · Who we are · Our mission (three themes) · Why we give · What we do · Why together · How it works · Figures · About the founder · Signature quotes · Become one of us (form) · Footer

## Files

| File | What it does |
|---|---|
| `index.html` | The page and all its text |
| `styles.css` | Brand colours, type and responsive rules |
| `main.js` | Hero slider (6 s), quote slider (5 s), dropdowns and the contact form |
| `images/` | Photos |
| `favicon.svg` | Browser tab icon |

## Brand basics

- Colours: Blush `#FBEFEF`, Petal `#F4DCDD`, Rose `#E9BCC0`, Old rose `#D4A5A8`, Bordeaux `#7A1F35`, Midnight `#1C2A4A`, Slate `#46506C`
- Typeface: Helvetica Neue
- Shapes: arched photo frames and soft organic blobs
- See *The Doyennes Brand Book* for the full rules

## Contact form

"Become one of us" saves each request in Supabase (project `the-doyennes`, table `meeting_requests`). You can see them in the Supabase dashboard under **Table Editor**. The key in `main.js` is the publishable (public) key. Never put a secret or service-role key in this repo.

## Run locally

```bash
python3 -m http.server 4173
```

Then open http://localhost:4173.
