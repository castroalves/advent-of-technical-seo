# Day 11 Solution: Valid `hreflang` & Canonical in View Source, Ignored by Google

[← Back to Day 11 Challenge](./README.md)

## Root Cause & Fix

- **Root cause:** Under the **HTML5 parsing spec**, `<head>` only permits metadata elements (`title`, `meta`, `link`, `script`, `style`, `base`, and valid metadata inside `<noscript>`).
- **What breaks Google's parser:** When a WordPress `wp_head` plugin hook or GTM snippet injects a body-only element (`<img>`, `<iframe>`, `<div>`, `<p>`, or a tracking pixel inside `<noscript>`) *above* your SEO tags, browsers and Googlebot's HTML parser **automatically close `</head>` and open `<body>`**.
- **The impact:** Every tag below that line—`canonical`, `hreflang`, `meta robots`—lands inside `<body>`, where Google ignores `<head>`-only directives even though `View Page Source` shows them neatly inside `<head>`.

## Verify in 30 Seconds

Never trust raw **View Page Source**. Open **Chrome DevTools → Elements** (parsed DOM) or **GSC URL Inspection → View Tested Page → HTML** and check whether `canonical` and `hreflang` actually sit inside `<head>` or spilled into `<body>`:

```html
<head>
  <title>Product X</title>
  <!-- WordPress plugin or GTM injecting a body-only tag closes </head> early! -->
  <noscript><img src="https://pixel.example.com/t.gif" height="1" width="1" /></noscript>
  <link rel="canonical" href="https://example.com/en-us/x" />
  <link rel="alternate" hreflang="en-gb" href="https://example.com/en-gb/x" />
</head>
```

## Production Takeaway

WordPress `wp_head` hook collisions and tag managers are the #1 silent killers of `<head>` integrity. Always render SEO directives (`charset`, `title`, `meta robots`, `canonical`, `hreflang`) at priority `0`–`1` at the very top of `<head>`, above third-party scripts and pixels.
