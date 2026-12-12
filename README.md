# BuzzPilot website

Live at https://jacckyai.github.io/buzzpilot/ . GitHub Pages redeploys from `main` about a minute after every push.

## Files

- `index.html`: the whole landing page, with HTML, CSS and JS inline and no build step
- `privacy.html`, `terms.html`, `refunds.html`: the legal pages
- `brand/`: the mark, the wordmark and the chrome pointer animation, `pointer-chrome.webm` plus the still `pointer-chrome.webp`
- `favicon-32.png`, `apple-touch-icon.png`, `og-image.png`, `icon-512.png`: icons and the share image

## Rules for editing

- Keep the look: dark ink `#09090b`, text `#f4f4f5`, muted `#9a9aa2`, amber accent `#FFB224`, fonts Geist and Geist Mono.
- Copy sounds casual and plain. No em dashes.
- BuzzPilot is a visual study copilot for supported Buzz question activities. It can enter AI-generated suggestions into supported answer fields and currently pauses before final quiz submission. Do not describe it as read-only or imply universal activity support.
- Describe user review, academic-integrity responsibilities, data handling and unsupported activity types accurately. Copywriting does not guarantee Chrome Web Store or payment-provider approval.
- Keep `privacy.html` and `terms.html` aligned to actual extension behavior and deployed data/payment services; checkout is not currently enabled.
- Keep `og:image` as the full URL so link previews work.
- After editing, check the page on desktop and at phone width. Do not commit or push unless explicitly requested.
