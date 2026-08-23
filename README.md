# Manish Dhangar — Personal Portfolio

Single-file portfolio. No build step, no dependencies to install — open `index.html`
in a browser and it works. The only external calls are Google Fonts (CDN), the public
GitHub API (for the GitHub section), and Formspree (contact form) — all client-side, no server needed.

## Files

- `index.html` — the whole site (structure, styles, and behavior)
- `robots.txt`, `sitemap.xml` — basic SEO plumbing, pointing at `manishdhangar.com`
- `resume.pdf` — **not included.** Add your resume PDF here (exact filename `resume.pdf`) and the
  Resume section activates its preview/download buttons automatically. Until then it shows a
  "not found yet" message instead of a broken link.
- `photo.jpg` — **not included.** The hero and About section currently show an "MD" initials
  placeholder instead of a photo.

## Things to fill in before you publish

1. **Your photo** — in `index.html`, search for `about-photo` and swap the placeholder
   `<span class="initials">MD</span>` for `<img src="photo.jpg" alt="Manish Dhangar">`. Drop the
   image file next to `index.html`.
2. **Resume** — add `resume.pdf` next to `index.html`.
3. **Contact form** — search for `FORM_ENDPOINT` near the bottom of the file and replace
   `'https://formspree.io/f/your-form-id'` with your real Formspree (or Web3Forms) endpoint.
   Right now submitting the form will fail gracefully with an error message until you do this.
4. **Project links** — search for `projectsData` near the top of the `<script>` block. Every
   project currently has `github:"#"` and `demo:"#"` — replace those with real repo/live URLs
   as each project is ready to share.
5. **Achievements** — search for `achievementsData`. It currently holds three placeholder cards
   (dashed borders) so nothing false is claimed about you. Replace `title`, `meta`, and `desc`,
   and set `filled:true` to switch a card to a solid border once it's real.
6. **Domain** — `robots.txt`, `sitemap.xml`, and the Open Graph tags in `index.html` all point at
   `https://manishdhangar.com` as a placeholder. Update these once you know your real URL
   (Netlify/Vercel/GitHub Pages all give you one for free before you attach a custom domain).

## Everything else that's editable

Near the top of the `<script>` tag at the bottom of `index.html` you'll find plain data arrays —
`educationData`, `interestsData`, `skillsData`, `languagesData`, `projectsData`, `achievementsData`,
`journeyData`, `learningData`, `goalsData`. The whole page renders from these, so adding a skill,
a timeline entry, or a project card is a matter of adding one object to the matching array — no
need to touch any HTML or CSS.

Colors, fonts, and spacing live in the `:root { ... }` block at the top of `<style>`. Changing
`--accent` changes the amber accent color site-wide.

## Deploying

Same flow you've used before:

1. Push this folder to a GitHub repo (or drag-and-drop into Netlify).
2. **Netlify:** drag the folder onto app.netlify.com/drop, or connect the repo for auto-deploys.
3. **GitHub Pages:** push to a repo, enable Pages on the `main` branch, root folder.
4. **Vercel:** `vercel` in this folder, or import the repo from the dashboard.

No build command needed — it's a static site.
