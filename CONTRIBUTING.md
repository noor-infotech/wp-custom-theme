# Contributing to Fastra

Thank you for considering a contribution.

## How to contribute

1. Fork this repository.
2. Create a branch from `main` for your change.
3. Make your change, keeping it small and focused.
4. Test it on a local WordPress installation: activate the theme, visit the home page, a single post and a page using the Full Width template, and check the Customizer controls.
5. Open a pull request against `main`, describing what changed and how you tested it.

## What we accept

- Bug fixes with a clear description of the problem and the fix.
- Small improvements to templates, styles or the Customizer, with a reason.
- Documentation fixes.

## What we do not accept without discussion first

- Large new features — open an issue first and describe the idea.
- New dependencies, build steps or plugins.
- Changes to the license.

## Code style

- Follow the existing WordPress PHP style in `functions.php` and the templates.
- Keep the theme dependency-free: no build step, no JavaScript framework.
- Use the `fastra` text domain for any new translatable strings, and the `fastra_` prefix for new functions.

## Reporting a bug

Open an issue with: WordPress version, PHP version, what you did, what you expected, and what happened instead. Screenshots help.
