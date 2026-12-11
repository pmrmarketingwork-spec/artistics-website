# Artistics Website

The website for Artistics, the fine art logistics division of PMR.

## Project structure

```
index.html                     ← the page itself
assets/
  css/style.css                ← all styling (colors, fonts, layout, animations)
  js/script.js                 ← all interactivity (menu, scroll effects, counters, form)
  images/
    logos/                     ← brand + institution logos
    photos/                    ← all photography
blog/
  index.html                   ← the Blog page (list of articles)
  *.html                       ← one file per article
_templates/                    ← article + card templates (not published)
tools/site.py                  ← new-post and sync commands (not published)
vercel.json                    ← redirects from the old /insights/... addresses
robots.txt                     ← tells search engines they can crawl the site
sitemap.xml                    ← tells search engines what pages exist
```

Everything is plain HTML/CSS/JS. No build tools, no framework, no `npm install`
required — you can double-click `index.html` and the whole site, including the Blog, works straight from the folder on your computer. All links are relative, so it behaves the same online.

---

## Making common edits

### Change a color
Open `assets/css/style.css` and scroll to the very top. Every color used
anywhere on the site is defined once, at the top, as a variable:

```css
:root{
  --ivory:#FBF7EE;
  --indigo:#221D5B;
  --gold:#B1852B;
  ...
}
```

Change a value here and it updates **everywhere that color is used** on the
whole site. You never need to hunt through the file for individual colors.

### Swap a photo
Every image is a normal file in `assets/images/logos/` or
`assets/images/photos/`. To replace one:

1. Name your new image exactly the same as the file you're replacing
   (e.g. `hero-statue.png`), and drop it in the same folder, overwriting the
   old one.
2. That's it — no HTML editing needed, since `index.html` just points to that
   filename.

If you want to *add* a new image somewhere rather than replace one, add the
file to the right folder, then in `index.html` find the relevant `<img
src="...">` tag and point it at your new filename.

### Change text/copy
All the visible text lives directly in `index.html` — search for the words
you want to change and edit them there. No placeholders or templating.

### Change an animation/transition
Search `assets/css/style.css` for `transition` or `@keyframes` — every
animated effect (hover states, the scrolling logo marquee, scroll-reveal,
counters) is defined in one of those two places, each labeled with a comment
like `/* ---------- Hero ---------- */` marking which section it belongs to.

---

## The Blog

The blog is already set up. The "Blog" link is in the header and footer, it
opens `/blog/` (a listing of all articles), and each article lives at
`/blog/your-article-name.html`.

### Publishing a new article (about 2 minutes)

Needs Python 3 (already on most computers). From the project folder run:

```
python3 tools/site.py new-post "Your Article Title" \
  --description "One or two sentences (about 140-160 characters) that will show on Google." \
  --category "Fine Art Handling" \
  --image assets/images/photos/YOUR-PHOTO.jpg \
  --image-alt "Describe what the photo shows"
```

This automatically:
- creates `blog/your-article-title.html` with the SEO tags already filled in
  (title, description, canonical URL, Open Graph/Twitter, `BlogPosting` and
  breadcrumb structured data);
- adds the article to the top of the Blog page (the newest article is shown large);
- adds the article to `sitemap.xml`.

Then open the new file, find `<!-- WRITE THE ARTICLE HERE -->` and write inside
`<div class="prose">` using the building blocks listed in the comment
(`<h2>`, `<p>`, `<ul>`, `<figure>`). Commit and push; Vercel publishes it.

Put the photo you use in `assets/images/photos/` first. Keep it under about
200 KB where you can (resize before uploading), because speed helps ranking.

### SEO rules the template already follows (keep them when writing)
- Exactly one `<h1>` (the title). Use `<h2>`/`<h3>` for everything inside.
- Every image has a descriptive `alt`.
- Link to other pages on the site where it fits (for example `/#what-we-do`,
  `/#contact`, or another article). Internal links help Google.
- Use a short, readable URL. Change it only by renaming the file, and never
  rename a live article without also adding a redirect in `vercel.json`.
- Update the `dateModified` value in the article's JSON-LD when you make
  a major edit.

### The five launch articles
The five articles from `Artistics_Five_Website_Blogs.docx` are published at
`/blog/<slug>.html`. The `/insights/<slug>` addresses from the document redirect to
them (see `vercel.json`). Their cover photos are Artistics' own project photos
(`assets/images/photos/blog-*.jpg`), so no outside image licence applies.

Before promoting them, run through the document's publishing checklist:
confirm every service named is offered on the routes you serve, and have your
operations team review the customs, insurance and conservation statements.

### Changing the menu or footer
Edit the header/footer **once in `index.html`**, then run:

```
python3 tools/site.py sync
```

which copies it into the Blog page and every article.

### Adding another kind of page later
Copy `_templates/post.html`, strip the article parts, keep the header/footer
markers (`HEADER:START` / `FOOTER:START`) so `sync` keeps them updated, and
add the URL to `sitemap.xml`.

Note: links are relative on purpose (`assets/...` on the home page, `../assets/...` and `../index.html#contact` inside `blog/`), so the site opens correctly from your computer and online. In new pages inside `blog/`, copy that style. Do not start links with `/`.

---

## Deploying with GitHub + Vercel

1. Push this whole folder to a GitHub repository.
2. In Vercel, "Import Project" → select the repo. Leave all build settings
   blank/default (this is a static site, so there's nothing to build).
3. Connect your custom domain in the Vercel project's **Settings → Domains**
   tab, and update your domain's DNS records as Vercel instructs.
4. Every time you push a change to GitHub, Vercel redeploys automatically.

### Before you go live — update these placeholders
- `robots.txt` and `sitemap.xml` both assume the domain `artistics.co.in`.
  If that's not the final domain, update both files.
- The enquiry form sends through Web3Forms. The access key is set near the top of the form code in `assets/js/script.js` (`WEB3FORMS_ACCESS_KEY`). Enquiries arrive at the email you registered with Web3Forms. In your Web3Forms dashboard, you can limit the key to your website domain. To change the receiving email, create a new key for that email and paste it there. Attachments are not supported by the free plan, so the form asks people to email files.

## SEO notes
- Title, meta description, Open Graph tags, and structured data (JSON-LD)
  are already set in the `<head>` of `index.html` — update the description
  text there if your positioning changes.
- Splitting into real image files (rather than one giant embedded file) is
  itself a meaningful SEO/performance win: pages load faster, and Google's
  Core Web Vitals (a ranking factor) score much better this way.
- Every image has descriptive `alt` text already written — keep that habit
  for any images you add later.
