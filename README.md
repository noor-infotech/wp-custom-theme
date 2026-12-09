# Fastra — WordPress Starter Theme

A lightweight, fast, customisable WordPress starter theme by Noor Infotech.

Fastra is a minimal starting point for building a WordPress site, not a full-featured theme. It gives you a clean header, footer, post list and Customizer controls, and leaves the rest to you.

> **Status:** v1.0.0 — starter theme, actively maintained as part of Noor Infotech's open-source work. See [Roadmap](#roadmap).

## Features

- Title tag, post thumbnails, custom logo and HTML5 support
- One navigation menu (Primary Menu)
- Customizer controls:
  - Primary colour (default `#0073aa`)
  - Container width, 800–1600 px (default 1200 px)
- Clean, minimal CSS in `assets/css/main.css` and a small JavaScript file in `assets/js/main.js`
- Full Width page template (`page-templates/full-width.php`)
- Translation-ready text domain: `fastra`

## What is not included

Be aware of these limits before you use Fastra on a live site:

- No `screenshot.png` yet, so the theme shows a placeholder image in Appearance → Themes.
- No `single.php`, `page.php`, `archive.php`, `search.php`, `404.php` or `comments.php` — posts and pages are rendered through `index.php` and the Full Width template.
- No sidebar or widget areas.
- No block patterns or block styles.
- The Theme URI and Author URI in `style.css` still point to `example.com` placeholders.

These are on the roadmap below. If you need a complete theme today, Fastra is not yet that theme.

## Requirements

- A WordPress installation
- No plugins required

## Installation

The theme folder is `fastra/` inside this repository.

1. Download or clone this repository.
2. Copy the `fastra/` folder into `wp-content/themes/` on your WordPress site, so you have `wp-content/themes/fastra/style.css`.
3. In WordPress, go to **Appearance → Themes** and activate **Fastra**.
4. Go to **Appearance → Menus** and assign a menu to the Primary Menu location.
5. Optional: go to **Appearance → Customize → Theme Colors** and **Layout** to set the primary colour and container width.

## Structure

```text
wp-custom-theme/
├── README.md
├── LICENSE
├── CHANGELOG.md
├── CONTRIBUTING.md
├── SECURITY.md
└── fastra/
    ├── style.css            # Theme header, version 1.0.0
    ├── index.php            # Post list
    ├── functions.php        # Setup, assets, Customizer
    ├── header.php
    ├── footer.php
    ├── page-templates/
    │   └── full-width.php   # Full Width page template
    └── assets/
        ├── css/main.css
        └── js/main.js
```

## Customisation

- **Primary colour:** Appearance → Customize → Theme Colors → Primary Color. It is applied as the `--fastra-primary` CSS variable and used for links.
- **Container width:** Appearance → Customize → Layout → Container Width (px).
- **Logo:** Appearance → Customize → Site Identity → Logo (custom logo support is enabled).
- **Templates:** assign the Full Width template to a page from the Page Attributes box in the page editor.

## Roadmap

- Add `screenshot.png`
- Add `single.php`, `page.php`, `archive.php`, `search.php` and `404.php`
- Replace the `example.com` placeholder URIs in `style.css`
- Add a sidebar / widget area (optional, only if users ask for it)

No dates are promised. Progress is tracked in GitHub Issues.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Bug reports and small, tested pull requests are welcome. Please do not submit a pull request that adds a whole new feature without opening an issue first.

## Security

See [SECURITY.md](SECURITY.md). Report vulnerabilities privately by email — do not open a public issue for them.

## License

GNU General Public License v2 or later (GPL-2.0-or-later). See [LICENSE](LICENSE).

WordPress themes are normally GPL-compatible, and `style.css` already declared GPL v2 or later. This repository now ships the full license text to match that declaration.

## Support

- Open an issue in this repository for bugs and questions about the theme.
- Website: https://noorinfotech.co.in
- Email: info@noorinfotech.co.in

Fastra is maintained by Noor Infotech & Software Solutions, Malegaon, Maharashtra, India.
