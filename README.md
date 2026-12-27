# Nurikabe Islands website

The site for [Nurikabe Islands](https://nurikabe.lenalab.si), a logic puzzle game for iOS and Android. It's a small Jekyll site, and GitHub Pages builds and deploys it on every push to `main`.

## Layout

```
_config.yml          site name, URL, contact email, store links
_layouts/            default (shell) → page (header + sand panel) / privacy
_includes/           head, nav, footer, page header, panel, icons/
_data/
  i18n.yml           nav and footer labels per language
  rules.yml          How to Play (home)
  look.yml           store images (home)
  features.yml       feature cards (home)
  faq.yml            FAQ (support), answers in Markdown
  privacy/en.yml     privacy policy, one file per language
assets/css/          base.css (shared) + home / support
assets/images/       icon, header picture, store images
assets/fonts/        Nunito
index.html, support.html, privacy*.html    pages (front matter + markup)
```

`CNAME`, `app-ads.txt`, `robots.txt` and `sitemap.xml` stay at the root, where crawlers and ad networks expect them.

## Editing

- **Copy:** usually a YAML file in `_data/`.
- **Privacy policy:** edit `_data/privacy/<lang>.yml` and update `updated`. `privacy.html` and `privacy-en.html` (the App Store link) both show the English text.
- **New privacy language:** add `_data/privacy/<lang>.yml`, its labels in `_data/i18n.yml`, a `privacy-<lang>.html` stub, and an entry under `translations` in `_layouts/privacy.html`.

- **Pictures:** they come from the app repo, `nurikabe`. `sea.jpg` is `art/store/website/sea.png`, rendered by `tools/art/store/site_hero.py`; the six store images (560 px wide) and `share.jpg` (1200 px) are from `art/store/screenshots/`.

## Preview

```bash
gem install jekyll
jekyll serve        # http://localhost:4000
```
