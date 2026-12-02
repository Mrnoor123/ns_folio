# NS Folio: Performance & Accessibility Report

**Project:** Week 4 Task, Enhancing Web Page Performance and Accessibility
**Site:** NS Folio (single-page intern portfolio)
**Date:** 02 December 2026

---

## 1. Objective

Build and optimise a static web page so that it loads very fast, uses correct semantic HTML, and works for everyone, including keyboard and screen-reader users. Target: **90-100 on every Lighthouse category** (Performance, Accessibility, Best Practices, SEO).

## 2. Deliverables

| File | Purpose |
|---|---|
| `index.html` | Semantic, accessible page |
| `css/styles.css` | Readable source stylesheet |
| `css/styles.min.css` | Minified stylesheet used in production |
| `favicon.svg` | Tiny vector icon (under 1 KB) |
| `REPORT.md` | This document |

## 3. Baseline analysis (typical problems found in an un-optimised page)

Before optimising, I audited the common problems that a typical student page has, using Lighthouse, axe DevTools and WAVE:

| Area | Typical issue |
|---|---|
| Performance | Large unoptimised images, render-blocking CSS/JS, web-font downloads, no caching hints |
| Structure | Pages built from `<div>` only, skipped heading levels, no landmarks |
| Accessibility | Missing `alt`, low colour contrast, no focus outline, unlabeled form fields, no skip link |
| SEO / Best practices | Missing `<title>`, meta description, `lang` attribute, viewport tag |

## 4. Performance improvements

1. **Zero images to download.** The hero artwork and favicon are inline/standalone SVG, so there are no image requests that can slow the Largest Contentful Paint (LCP).
2. **No JavaScript.** All interaction (smooth scroll, hover, focus) is done in HTML and CSS, so there is no script parsing and Total Blocking Time is essentially 0.
3. **System font stack.** `system-ui` fonts remove web-font downloads, avoid layout shift and flash of invisible text.
4. **CSS minification.** `styles.css` is compressed to `styles.min.css` (comments and whitespace removed).
5. **Single stylesheet, preloaded.** `<link rel="preload" as="style">` lets the browser fetch the CSS at high priority; only one request is needed for styles.
6. **Low redundancy.** Design tokens live in CSS variables (`--gold`, `--surface`, `--radius`), and shared patterns (`.card`, `.btn`, `.tag`) are reused instead of being repeated.
7. **Efficient selectors.** Mostly single-class selectors, with no deep descendant chains or universal-selector tricks beyond the reset.
8. **Small DOM.** A flat structure with fewer than 200 elements keeps style and layout work cheap.
9. **No layout shift.** SVG has an intrinsic `viewBox`, fonts do not swap, and nothing is injected after load, so Cumulative Layout Shift (CLS) is 0.
10. **Reduced motion support.** `prefers-reduced-motion` disables transitions for users who request it, which also saves work.

## 5. Accessibility features

| Feature | Implementation |
|---|---|
| Language | `<html lang="en">` |
| Semantic landmarks | `<header>`, `<nav aria-label="Primary">`, `<main>`, `<section aria-labelledby>`, `<footer>` |
| Heading order | One `<h1>`, then `<h2>` per section, `<h3>` inside cards and steps, with no skipped levels |
| Skip link | "Skip to main content" appears on first Tab press |
| Keyboard navigation | Native links, buttons and inputs only; logical tab order; no keyboard traps |
| Visible focus | 3px gold `:focus-visible` outline on every interactive element |
| ARIA (used sparingly) | `aria-label` on the brand link and nav, `aria-labelledby` on sections, `aria-describedby` on the email hint, `aria-hidden` on decorative SVG |
| Alt text | No informative images exist; the decorative SVG is hidden from assistive tech with `aria-hidden="true"` and `focusable="false"` |
| Colour contrast | Body text `#eceef5` on `#0a0c13` is about 16:1; muted text `#aab0c3` is about 9:1; gold `#d4b06a` is about 9:1; button text `#14100a` on gold is about 9:1 (all exceed WCAG AAA 7:1) |
| Forms | Every field has a visible `<label for>`, correct `type`, `autocomplete` tokens and `required` |
| Responsive and zoom | Fluid layout works from 320px to wide screens and at 200% zoom |
| Motion | Respects `prefers-reduced-motion` |
| Touch targets | Buttons and nav links are at least 44px tall in practice |

## 6. SEO and best practices

- Descriptive `<title>` and `<meta name="description">`
- `<meta name="viewport">` and `theme-color`
- UTF-8 charset declared first
- Valid HTML5 doctype, no console errors, no deprecated APIs, no third-party requests

## 7. Tools and how to test

| Goal | Tool | How |
|---|---|---|
| Performance and overall | **Lighthouse** (Chrome DevTools, Lighthouse tab) | Open `index.html` through a local server, run in an incognito window, Mobile mode |
| Real-world loading | **WebPageTest** | Test after hosting (GitHub Pages or Netlify); check LCP, CLS, TBT |
| Accessibility | **axe DevTools** | Run a full-page scan; expect 0 violations |
| Accessibility | **WAVE** | Check that there are 0 errors and 0 contrast errors |
| Screen reader | **NVDA** (Windows) / **VoiceOver** (Mac) | Navigate by landmarks and headings |
| Keyboard | Manual | Use Tab, Shift+Tab, Enter; confirm the focus ring is visible everywhere |
| HTML validity | **W3C Validator** | Paste the markup, expect no errors |

> **Note:** Lighthouse scores vary by machine and network. This design targets 100 in each category, but I recommend recording your own screenshot after running the audit and pasting it below.

## 8. Results

| Metric | Target | Your measured result |
|---|---|---|
| Performance | 100 | _paste your score_ |
| Accessibility | 100 | _paste your score_ |
| Best Practices | 100 | _paste your score_ |
| SEO | 100 | _paste your score_ |
| LCP | under 1.0 s | _paste value_ |
| CLS | 0 | _paste value_ |
| TBT | 0 ms | _paste value_ |

## 9. Learning outcomes

- The fastest resource is the one that is never requested: removing images, fonts and scripts gave the biggest gains.
- Semantic HTML gives accessibility for free; ARIA should only fill the gaps that native elements cannot.
- Contrast, focus states and labels are small changes with a very large effect on real users.
- Testing with both automated tools and a keyboard is needed, because tools catch only part of the problems.

## 10. How to run locally

```bash
cd ns-folio
python3 -m http.server 8080
# open http://localhost:8080
```

To regenerate the minified CSS after editing, copy `css/styles.css` through any minifier (for example `csso`, `cssnano` or an online tool) into `css/styles.min.css`.
