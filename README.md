# For the Love of Bikes — website concept

A responsive, dependency-free static website prototype for Brenda Zimmerman. Includes homepage, four experience pages, an illustrated landscape visual system, mobile navigation, FAQ accordions and a three-step simulated booking flow. No backend, payment, live calendar, contact submission, analytics or personal data collection. Sample pricing, dates, locations and credential currency are not verified for launch.

## Preview locally
Open `index.html` in your browser, or run `python3 -m http.server 8000` from the repository root and visit http://localhost:8000. Original site photo links require an internet connection; illustrated backgrounds provide a fallback. Replace the linked images with locally stored approved, higher-resolution photographs before publishing.

## GitHub + Cloudflare Pages
1. Create a new **private** GitHub repository called `for-the-love-of-bikes` (or another name). Do not use the existing production domain or overwrite the current site.
2. Unzip the project and upload its contents to the root of the repository (not the outer folder), or use:

```bash
 git init
 git add .
 git commit -m "Initial outdoor guiding website concept"
 git branch -M main
 git remote add origin https://github.com/YOUR-USERNAME/for-the-love-of-bikes.git
 git push -u origin main
```

3. In Cloudflare Pages create a project, connect the GitHub repository, select `main`, set framework preset to None, leave build command empty and use `.` as output directory. Use the generated preview URL; keep the current DNS unchanged. If a private review is necessary, protect the deployment with access controls (noindex is not privacy protection).
4. For production, connect a verified scheduling provider and replace `data-book` demo buttons with its hosted booking URL or embed. Verify all inventory, participant waivers, payment, cancellation, permissions, contact details, credentials and real imagery. Remove prototype notices and `noindex,nofollow` only after approval; add canonical URLs, sitemap, privacy policy, and analytics consent as applicable. Redirect legacy URLs appropriately. Review whether ski instruction can be directly booked or should be referred to an authorized provider.

## Files
- `index.html`: homepage
- `coaching.html`, `guided-rides.html`, `clinics.html`, `ski.html`: service landing pages
- `assets/styles.css`: entire site design (plain CSS)
- `assets/app.js`: menu and booking demonstration; service data are at the top of this file
- `assets/services.json`: service content reference (not loaded at runtime)
- `assets/mark.svg`, `terrain.svg`, `snow.svg`: original concept graphics

## Source and approvals
Public original website: https://fortheloveofbikes.com/ and https://fortheloveofbikes.com/private-coaching-2/. The coach bio identifies Brenda as Brenda Zimmermann Thorpe; the requester referred to Brenda Zimmerman, so public-facing copy uses Brenda only. Original coach bio lists PMBIA Level 2 Technical & Air, BICP Level 1, WFA and winter teaching in Park City. The existing site also publishes the contact phone and email used here. Existing coach and community photos are referenced from their original public URLs for concept review; obtain permission and local copies before deployment. Hero and winter landscape graphics are original illustrative placeholders, not location photographs. No testimonials or confirmed event dates were fabricated. The current business and website remain unchanged.
