# clegg-law-group
Website for The Clegg Law Group, focused on U.S. citizenship renunciation, citizenship claims, and green card abandonment for clients abroad.

## What's here

A static website: plain HTML pages, no build step.

- `index.html`: home page; `faq.html`, `disclaimer.html`
- `insights.html`: articles and podcast listing, filled from `posts.json`
- `blog-*.html`: one page per article
- `img/`: illustrations and icons

To add an article, add its page and an entry in `posts.json` under `articles`. Also add a matching card inside `#article-list` in `insights.html`, so the article is linked in the page's HTML (search engines may not run the script that reads `posts.json`), and add the page to `sitemap.xml`.
