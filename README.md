# SemaTech website

Plain HTML, CSS and JavaScript. No build step, no dependencies, no third-party requests.

## Open it

1. Unzip the folder and open it in VS Code.
2. Open `index.html` in a browser, or use the **Live Server** extension.

## Before you publish (3 steps)

1. **Contact details.** Open `js/main.js` and edit the `SETTINGS` block at the very top:
   - `email`: your official SemaTech address
   - `whatsappNumber`: digits only, country code first (`082 123 4567` becomes `27821234567`)

   Until you do this, the WhatsApp buttons and email link stay hidden and the contact form tells visitors it isn't switched on yet. Nothing broken is ever shown.
2. **Founder photo.** Save your photo as `assets/aboutFounder.jpg` (about 600 x 750 px, under 150 KB), then in `aboutus.html` change `assets/aboutFounder-placeholder.svg` to `assets/aboutFounder.jpg`.
3. **Run the checker.** `python3 tools/check_site.py` (Python 3 only, nothing to install). It must say "All checks passed", and it lists anything from steps 1-2 you haven't done yet.

Then: read `privacy.html` and make sure it is accurate for how you really work. If you ever add analytics, cookies, a form service, embedded maps or videos, **update the privacy notice and the Content-Security-Policy first** (see "Security" below).

## Folder map

```
index.html ... privacy.html, 404.html   the pages
css/style.css                           all styling; colours are the tokens at the top
css/no-js.css                           small fallback when JavaScript is off
js/main.js                              menu, contact links, accordion deep-links, form
assets/                                 logo, favicon, fonts (self-hosted, OFL licensed)
tools/check_site.py                     the automated checker
docs/STANDARDS.md                       which course standards were applied, and where
_headers, robots.txt                    hosting files
```

## Changing the colours

Everything is in the `:root` block at the top of `css/style.css`.

| Token | Value | Used for |
|---|---|---|
| `--turq` | `#2fd3c3` turquoise | buttons, accents, current-page marker |
| `--cyan` | `#19c8ea` cyan | buttons, hero mock-up, accents |
| `--sky` | `#5bbdf2` sky blue | gradients, dividers, dots |
| `--bg` / `--wash` | `#f3fafe` / `#e1f2fc` | page and band backgrounds |
| `--ink` / `--soft` | `#0a2b3d` / `#3b5869` | headings / body text |
| `--teal` | `#07768a` | links and small text accents |

Rule of thumb: the three bright blues are for **fills**. Text on a light background uses `--ink`, `--soft` or `--teal`, because bright cyan text on white fails the contrast standard. After changing any colour, run the checker; it re-tests contrast for you.

## Testing

`python3 tools/check_site.py` checks every page for: one `<h1>` and no skipped heading levels, alt text, form labels, dead links and dead `#anchors`, navigation consistency, inline code that the security policy would block, and WCAG contrast of the colour pairs.

This build was also verified in a real browser (Chromium) at desktop and phone size with axe-core (WCAG 2.2 AA, 0 violations on all 9 pages), html-validate (0 errors), and scripted tests of the mobile menu, keyboard use, accordion deep-links and the contact form, including attempted script injection.

## Security

- **Content-Security-Policy** (in every page's `<head>`): only your own files may load. This is why there is no inline JavaScript or CSS, and why fonts are self-hosted. If you add a third-party service you must add its address to the policy in every page (and in `_headers`).
- The contact form validates on the page, accepts only the listed services, strips control characters, caps length, includes a hidden spam trap, and writes messages with `textContent` (never `innerHTML`). **Note:** page validation is a convenience, not security. If you later send form data to a server, validate it again there.
- External links use `rel="noopener noreferrer"`.

## The contact form

It prepares an email in the visitor's own email app. That needs no server, but it doesn't work for visitors without a mail app configured, which is why WhatsApp is offered too. When you want submissions to arrive without a mail app, connect a form service (Formspree, Netlify Forms, Web3Forms or similar), and update the privacy notice and Content-Security-Policy (`form-action`) to match.

## Licences

Fonts: Bricolage Grotesque and Figtree, SIL Open Font License 1.1 (licence texts in `assets/fonts/`).
