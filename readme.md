# Artistics website (artistics.co.in)

Plain HTML, CSS and JavaScript. No build step. Every link is relative, so the
site works when you double-click `index.html` and when it is hosted on Vercel.

## Folder layout

```
index.html                 home page
blog.html                  blog listing page
<article-name>.html        one file per blog article (5 so far)
css/style.css              all styles (colors are at the top, in :root)
js/script.js               menu, animations, enquiry form
images/                    every image (logos and photos), lowercase names
robots.txt                 crawl rules and sitemap location
sitemap.xml                list of pages for Google
readme.md                  this file
```

Rules for new files: lowercase letters, numbers and hyphens only, no spaces
(for example `bronze-sculpture.jpg`). The server is case-sensitive, so the name
in the code must match the file name exactly.

## Publishing with GitHub and Vercel

1. In GitHub, create a repository (or open the existing one).
2. Put the **contents** of this folder at the top level of the repository, so
   `index.html` is visible on the repository's first page (not inside a folder).
3. In Vercel, import the repository. Framework Preset: **Other**. Leave Build
   Command and Output Directory empty. Root Directory: leave empty (`./`).
4. Deploy, then add `artistics.co.in` under Project > Settings > Domains.
5. After it is live, submit `https://artistics.co.in/sitemap.xml` in Google
   Search Console.

## Adding a blog article

1. Duplicate an existing article file (for example
   `protecting-art-in-transit.html`) and rename it, for example
   `my-new-article.html`.
2. Edit these in the new file: `<title>`, meta description, canonical URL
   (`https://artistics.co.in/my-new-article.html`), the `og:` and `twitter:`
   tags, the two JSON-LD blocks (headline, date, URL), the date shown on the
   page, the cover image and the text inside `<div class="prose">`.
3. Put the cover image in `images/`.
4. Copy one `<article class="post-card">` block in `blog.html` to the top of
   the list and update its link, image, title and text.
5. Add the new page to `sitemap.xml`.

## Enquiry form

The form sends through Web3Forms. The access key is near the top of the form
code in `js/script.js` (`WEB3FORMS_ACCESS_KEY`). Enquiries arrive at the email
the key was registered with.
