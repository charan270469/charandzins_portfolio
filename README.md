# Charandzins portfolio

This is a static website. Vercel deploys the files in `public/`; there is no build step.

## Deploy with Vercel and GitHub

Push this repository to GitHub, then:

1. Sign in to Vercel and select **Add New...** → **Project**.
2. Import `charandzins_portfolio` from GitHub and select the production branch (`main`).
3. Configure the project:
   - Framework Preset: **Other**
   - Root Directory: repository root (`/`)
   - Build Command: leave blank
   - Output Directory: `public`
   - Install Command: leave blank
4. Select **Deploy**. The project is configured for the `https://charandzins.vercel.app` hostname if that Vercel project name is available.

If Vercel assigns a different project hostname, update the `charandzins.vercel.app` origin in the HTML metadata, `public/robots.txt`, and `public/sitemap.xml`, then redeploy. The Vercel project domain is separate from any custom domain you own; add a custom domain from the project’s **Settings** → **Domains**.

The root `vercel.json` sets the static output directory, trailing-slash behavior, and response headers. No framework or build tool is required.

## Forms

The contact form submits to the Formspree endpoint `https://formspree.io/f/xzerjdyv`. The Testimonials page links to the Senja submission form at `https://senja.io/p/charandzins/r/testimonials`.

## Testimonials

The Testimonials page displays the Senja widget and links to the submission form; it does not embed the form itself. The homepage uses a separate scrolling Senja widget and keeps it hidden until at least three entries in `public/testimonials.js` have `published: true`.

Review and approve submissions in Senja. Both Senja widgets currently use a pinned/curated review source, so add approved reviews to the appropriate widget in Senja for them to appear there. To unlock the homepage widget, also add at least three approved entries to `public/testimonials.js` with `published: true`, then commit and push the update so Vercel deploys it. Optional fields in that file are `l` for a profile URL and `p` for a profile-photo URL.

Auto-approval is currently disabled in Senja, so new submissions remain subject to your approval. The two sample entries in `public/testimonials.js` are drafts (`published: false`); replace them with real, approved testimonials before publishing.

## SEO after deployment

Page titles, descriptions, canonical URLs, social-sharing metadata, structured data, `robots.txt`, and the sitemap are included. After the site is live:

1. Visit `/robots.txt` and `/sitemap.xml` on the deployed hostname and confirm their links use the same hostname.
2. Test the home page and key portfolio routes (for example `/work/social-media/` and `/work/bombay-tribe/`) directly, including a refresh on each route.
3. Check the deployed pages with Google’s Rich Results Test and PageSpeed Insights.
4. Add the site to Google Search Console and Bing Webmaster Tools, submit the sitemap, and request indexing. Rankings are not guaranteed by metadata alone.

The main search themes represented are freelance graphic designer in Hyderabad, brand identity, logo design, social media design, packaging, and UI/UX design. The existing DigiLeap, Bombay Tribe, and Indux Solar result claims are included as portfolio/experience content, not published testimonials.
