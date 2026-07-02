# Dharani V — Portfolio

A modern, responsive, ATS-friendly single-page portfolio built with plain HTML/CSS/JS (no build step required).

## File structure
```
portfolio/
├── index.html          # all sections: hero, about, skills, projects, experience, education, certifications, contact
├── css/style.css        # theme tokens, layout, responsive rules, animations
├── js/script.js          # theme toggle, nav, scroll-reveal, skill bars, scroll-to-top, contact form
├── assets/
│   └── Dharani_V_Resume.pdf   # downloadable resume (linked from Hero + Navbar)
└── README.md
```

## Run locally
No build tools needed. Either:
1. Double-click `index.html`, or
2. Serve it locally (recommended, avoids some browser file:// restrictions):
   ```bash
   npx serve .
   # or
   python3 -m http.server 5500
   ```

## Deployment

### Vercel
```bash
npm i -g vercel
cd portfolio
vercel
```
Framework preset: "Other" / static — no config needed.

### Netlify
- Drag-and-drop the `portfolio` folder into the Netlify dashboard, **or**
```bash
npm i -g netlify-cli
netlify deploy --prod
```

### GitHub Pages
```bash
cd portfolio
git init
git add .
git commit -m "Portfolio launch"
git branch -M main
git remote add origin https://github.com/Dharaniveerappan/portfolio.git
git push -u origin main
```
Then in the repo: **Settings → Pages → Deploy from branch → main / root**.

## Notes on content filled in for you
- **Project write-ups**: EventSphere, CreatorHub, FoodSave and FlavorHub only had titles + Behance/Figma links on hand, so their problem/achievement copy was written to match each concept professionally — please review and tighten with your own case-study details.
- **CareCircle**: its Behance link matched the one you gave for CreatorHub — double check and swap in the correct CareCircle Behance URL.
- **Zero Trust / Fake ID projects**: no repo link was provided, so both currently point to your GitHub profile — link the actual repos if they're public.
- **Experience dates**: the internship at Alfido Tech had no start/end date on the resume — add real dates in the Experience section for accuracy.
- **Contact form**: currently opens the visitor's email client via `mailto:` (works with zero backend). For a real inbox-delivered form, wire it to [Formspree](https://formspree.io) or [EmailJS](https://www.emailjs.com) — swap the `fetch`/action URL in `js/script.js`.

## Features included
- Sticky navbar with active-section highlighting + mobile hamburger menu
- Dark/light mode with saved preference (`localStorage`) and system-theme detection
- Scroll-reveal animations + animated skill bars (respects `prefers-reduced-motion`)
- Semantic HTML, skip-link, visible focus states, alt/aria labels — accessibility-checked
- SEO: meta description/keywords, Open Graph + Twitter cards, canonical tag, JSON-LD `Person` schema
- Resume download button (Hero + Navbar)
- Scroll-to-top button
- Fully responsive: desktop → tablet → mobile

## Enhancement suggestions
1. Replace placeholder `og:image` / canonical URL with your live domain once deployed.
2. Add real project thumbnails/screenshots to each project card (currently text-only cards).
3. Connect the contact form to Formspree/EmailJS for real message delivery + a spam honeypot field.
4. Add a `sitemap.xml` + `robots.txt` for stronger SEO once the domain is live.
5. Consider a React/Next.js rebuild later if you want animated route transitions or a blog/CMS-backed case-study page per project.
6. Run Lighthouse after deployment and compress `Dharani_V_Resume.pdf` if it's large, to keep performance scores high.
