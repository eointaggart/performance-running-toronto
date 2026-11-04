# Performance Running Toronto

Personal running coaching website for Eoin Taggart, hosted at https://performance-running.com/.

## Structure

- `index.html`: content, package prices, form and search/social metadata.
- `styles.css`: responsive layouts, colours and typography.
- `script.js`: mobile navigation, package selection and enquiry submission.
- `images/prt-hero.webp`: optimized decorative running image, not a portrait of Eoin or a client.
- `CNAME`: existing custom-domain configuration.
- `robots.txt` and `sitemap.xml`: search crawler discovery.

No build tools or dependencies are required. Serve the repository with any static web server, such as `python -m http.server 8000`.

## Enquiries

The existing Formspree endpoint is preserved. The form sends name, email, coaching interest, optional race/date and running goals. JavaScript provides submission feedback and retains input on error. Without JavaScript, native form submission works. The endpoint's account configuration and inbox delivery must be checked by the owner; no test enquiry was sent during the redesign.

## Content maintenance

Update prices in both the coaching cards and form options/data-plan attributes together. Confirm group schedules before changing them. Add testimonials only with genuine approved athlete feedback. No placeholder booking links or unverified testimonials are included.

## Publishing

The redesign branch is intended for review before merging into the branch used by GitHub Pages. The existing domain is preserved.

## Website pages

The site has five pages: `/`, `/coaching/`, `/about/`, `/group-corporate/`, and `/contact/`. Each folder contains its own `index.html`. Shared styles and behaviour remain in `styles.css` and `script.js`. Navigation and footer markup appear in each page; update all five when changing shared links. Serve the repository root with a static web server to preview root-relative links.

Coaching enquiry links pass a `plan` query parameter to the contact page; the form selects only known package options. Legacy home-page section links redirect to the corresponding pages. The sitemap lists all five canonical URLs.

## Homepage media

The homepage uses three supplied group photos and two muted training clips in a responsive gallery. `hero.js` controls navigation, rotation and playback. Reduced motion and data saver preferences start it paused. Only the active video loads; hidden clips pause. Images are WebP; videos are compressed H.264 MP4 without audio.

## Winter coaching

`/winter-coaching/` presents the spring 2027 campaign using the single $100 CAD/month coaching offer. Ten new places is a manually maintained campaign statement; update it on the homepage, coaching page and winter page as availability changes. The contact form accepts winter-specific enquiry options. Race names are examples; no race dates or affiliation are claimed.

The single coaching option retains the former Personalized inclusions. Monthly 1:1 biomechanics sessions are no longer advertised as an included tier. Winter enquiries identify the seasonal goal, not a different pricing tier. Old package query links resolve to the current offer.
