# Mawasim · مواسم

A clickable app prototype for **Mawasim**, a seasonal food experience concept for FoodSphere, built by a Kingdom University team for the FoodSphere Innovation Challenge.

**Student concept. Not an official Riyadh Oases app. All data is simulated; nothing you type leaves the page.**

## What you can try
- Sign in (any name and number) or continue as a guest
- Season page with events, news and today's schedule
- Mawasim passport with visa pages and stamps for every season
- AR creature hunt
- Nawa points, tiers and rewards
- Volunteering: open shifts, sign up, logged hours
- Studio (staff view): switch the season in one click, AI drafts, Canvas calibration

## Seasons
| Season | City | Months |
|---|---|---|
| Coffee & Honey | Abha | Dec – Feb |
| Taif Roses | Taif | Mar – Apr |
| Mango | Jazan | May – Jul |
| Hasawi Lime | Al-Ahsa | Aug – Sep |
| Pomegranate | Al-Baha | Oct – Nov |
| Dates (all year) | Riyadh | All year |

## Visitor-only or staff view
- **Hide staff views** (top right) hides the Studio and Tap terminal, leaving just the visitor app. It is remembered on that device.
- Add `#visitor` to the link to open the visitor-only app (good for QR codes), or `#staff` to show everything.

## Deploy
It is one static file (`index.html`) with everything inlined, so any static host works:
- **Vercel:** import the repo, framework preset "Other", no build command.
- **GitHub Pages:** Settings → Pages → Deploy from branch → `main` / root.
