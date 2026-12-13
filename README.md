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

The contact form submits to the Formspree endpoint `https://formspree.io/f/xzerjdyv`. Testimonial submissions use the Senja form at `https://senja.io/p/charandzins/r/testimonials`, embedded on the Testimonials page. The embedded form loads only when that page is opened; a link is available if the embed does not load.

## Testimonials

The Senja form collects the contributor's testimonial in Senja. It does not automatically sync submissions to this static website. To review and publish a testimonial:

1. Open the Testimonials page on the website, or share the [Senja testimonial form](https://senja.io/p/charandzins/r/testimonials) directly with a client.
2. The client submits their testimonial through Senja. If the embedded form is unavailable, they can open the same form in a new tab.
3. Review the submission in Senja and confirm you have permission to publish it.
4. Add the approved review to `public/testimonials.js`. Use `q` for the testimonial text, `n` for the contributor's name, and `r` for their role/company. You can also add `l` for a profile URL and `p` for a profile-photo URL. Set `published: true`.
5. Commit and push the update so Vercel deploys it. The review will then appear on the site.

The testimonial cards and homepage ticker remain hidden until at least three entries in `public/testimonials.js` have `published: true`. The two existing sample entries are drafts (`published: false`); replace them with real, approved testimonials before publishing.

## SEO after deployment

Page titles, descriptions, canonical URLs, social-sharing metadata, structured data, `robots.txt`, and the sitemap are included. After the site is live:

1. Visit `/robots.txt` and `/sitemap.xml` on the deployed hostname and confirm their links use the same hostname.
2. Test the home page and key portfolio routes (for example `/work/social-media/` and `/work/bombay-tribe/`) directly, including a refresh on each route.
3. Check the deployed pages with Google’s Rich Results Test and PageSpeed Insights.
4. Add the site to Google Search Console and Bing Webmaster Tools, submit the sitemap, and request indexing. Rankings are not guaranteed by metadata alone.

The main search themes represented are freelance graphic designer in Hyderabad, brand identity, logo design, social media design, packaging, and UI/UX design. The existing DigiLeap, Bombay Tribe, and Indux Solar result claims are included as portfolio/experience content, not published testimonials.
