# personal-blog

Personal blog built with [Hugo](https://gohugo.io/) and the [hugo-bearblog](https://github.com/janraasch/hugo-bearblog) theme, deployed on Cloudflare Pages.

---

## Prerequisites

- [Hugo (extended)](https://gohugo.io/installation/) installed locally
- Git

## Writing a blog post

```bash
hugo new blog/my-post-title.md
```

This creates `content/blog/my-post-title.md` with frontmatter:

```yaml
---
date: '2026-07-25T...'
draft: true
title: 'My Post Title'
---
```

Edit the file — set `draft = false` when ready to publish, and add `tags` as a list. Write the body in Markdown.

## Previewing locally

```bash
hugo server -D
```

Opens at `http://localhost:1313`. The `-D` flag includes drafts. Saved changes reload automatically.

## Building for production

```bash
hugo
```

Generates the static site into the `public/` directory.

## Creating a new page

```bash
hugo new my-page.md   # Top-level page
hugo new blog          # Creates content/blog/ section (do once)
```

## Customizing the blog

Place files in your project root to override theme files:

| File | What it does |
|---|---|
| `layouts/partials/custom_head.html` | Inject custom `<link>` or `<style>` tags |
| `layouts/partials/custom_body.html` | Inject custom `<script>` tags |
| `static/images/favicon.png` | Custom favicon |
| `static/images/share.png` | Social share preview image |

## Deploying

This site deploys automatically via **Cloudflare Pages** — every push to `main` triggers a build.

### Manual deploy

```bash
hugo
```

Then upload the `public/` directory anywhere (Netlify, Vercel, S3, etc.).

## Project structure

```
├── archetypes/          # Templates for `hugo new`
├── content/             # Markdown files (pages + blog posts)
├── layouts/             # Custom template overrides
├── public/              # Built output (gitignored)
├── static/              # Static assets (images, favicon)
├── themes/              # Theme as git submodule
│   └── hugo-bearblog/
└── hugo.toml            # Site configuration
```