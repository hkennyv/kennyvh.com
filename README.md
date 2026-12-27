# kennyvh.com

## Overview

My personal site and blog, at <https://kennyvh.com>. It is a static site built
with [Hugo](https://gohugo.io) and the
[Terminal](https://github.com/panr/hugo-theme-terminal) theme (a git submodule
pinned to a release tag), served by a Cloudflare Worker as static assets.

There is no JavaScript toolchain: no `package.json`, no `node_modules`, no
build step beyond `hugo`.

## Layout

```
content/            pages and posts (Markdown)
  _index.md         home page
  about.md          /about/
  contact.md        /contact/
  privacy.md        /privacy/ (linked from the Google OAuth consent screen)
  posts/            blog posts, served at /posts/<filename>/
static/             served as-is: images/uploads/, favicons, style.css
notebooks/          Jupyter notebook(s) used by posts; not published
themes/hugo-theme-terminal/   theme (git submodule)
hugo.toml           site config and menu
wrangler.jsonc      Cloudflare Worker config
.tool-versions      pinned Hugo version
```

`static/style.css` overrides the theme's colors to keep the site's original
green look.

## Local development

```sh
git clone --recurse-submodules git@github.com:hkennyv/kennyvh.com.git
# or, in an existing clone: git submodule update --init

hugo server -D                        # dev server with drafts, http://localhost:1313
hugo new content posts/my-post.md     # new post
hugo --minify                         # production build into ./public
```

Posts keep their filename as the URL, so name them like
`posts/2026-12-27-my-post.md` to get `/posts/2026-12-27-my-post/`. Put images in
`static/images/uploads/` and reference them as `/images/uploads/<name>`.

Hugo is pinned in `.tool-versions`. Keep it in sync with the `HUGO_VERSION`
build variable in Cloudflare (see below).

## Deploy

Pushing to `main` deploys the site. Cloudflare Workers Builds clones the repo
(including the theme submodule), builds it, and uploads `./public` as the static
assets of the Worker `kennyvh-com`.

Worker build settings (Workers & Pages -> the Worker -> Settings -> Builds):

- Build command: `hugo --minify`
- Deploy command: `npx wrangler deploy`
- Build variable: `HUGO_VERSION=0.173.2`

`wrangler.jsonc` configures the Worker:

- `assets.directory = ./public`, the Hugo output.
- `assets.not_found_handling = 404-page`, so unknown paths return the theme's
  `404.html` (status 404) instead of an empty response.
- `workers_dev = false` and `preview_urls = false`, so the only address is the
  custom domain below.

### Custom domain

Attach the domain in the Cloudflare dashboard, not in `wrangler.jsonc`: Worker
-> Settings -> Domains & Routes -> Add -> Custom domain -> `kennyvh.com`.
Cloudflare creates the DNS record and certificate. Repeat for
`www.kennyvh.com` if you want `www` to work. (The `kennyvh.com` zone is on
Cloudflare DNS, with Google Workspace mail records that must stay as they are:
MX, SPF and the DKIM TXT record, all DNS only.)

### Private blog

The private blog at `blog.kennyvh.com` is a separate repo and Worker
(`hkennyv/blog.kennyvh.com`) behind Cloudflare Access. This site hosts the public
`/privacy/` page that its Google sign-in links to.

## Updating the theme

```sh
git -C themes/hugo-theme-terminal fetch --tags
git -C themes/hugo-theme-terminal checkout <new-tag>
hugo --minify          # check it still builds
git add themes/hugo-theme-terminal && git commit
```

## History

This site was previously a Next.js app (a port of the Terminal theme) hosted on
Netlify with Netlify CMS. It was rewritten as a Hugo site on Cloudflare Workers
with all posts, pages and images preserved at the same URLs. The CMS admin was
removed; posts are edited as Markdown files in git.
