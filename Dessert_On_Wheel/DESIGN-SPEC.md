# Version 2 revision — December 8, 2026

This section supersedes conflicting details in the original specification below.

- Hero: original inline scalloped SVG panel in warm cream, striped brown exterior; desktop frame extends to the viewport margins. Layout follows the supplied Deux screenshot and screen recording: centered ornament and headline, isolated food image underneath, supporting copy left and CTA right. Mobile uses its own scalloped vector and a stacked arrangement.
- Typography: Fraunces (700, variable soft serif) for display headings, tags and marquee; DM Sans for body, navigation and controls. Google Fonts loaded via CSS with Georgia and Arial fallbacks. The supplied gelato typography screenshot is the inspiration; exact font identity is not verified.
- Hero assets: both user-supplied transparent waffle images converted to WebP with transparency retained, selected using accessible manual dots. No automatic rotation. Stacked waffle also used in the marquee and featured product.
- All other sections, menu entries and links retained.
- Rendering checked using inlined local fixtures at 1440, 1856, 820 and 390 px; browser file navigation and remote font retrieval are restricted in the test environment. Screenshots show local fallback typography. Verify Google Fonts and Maps in an internet-connected browser before deployment.

---

# Dessert On Wheel — design blueprint

Reference: https://deuxbakery.framer.website/ (home, about, menu, contact). Cross-check: https://mabtu.com/sites/deuxbakery (desktop 1440px and mobile 390px captures, 27 Sep 2026); https://www.framer.com/marketplace/templates/deux/.

## Observed structure
Desktop: centered brand with navigation on either side on dark stripes; hero with scalloped cream inset and isolated food photo, large condensed two-colour heading and tilted yellow sticker. Then featured menu (three image/category badges, three product cards), red story collage, two wavy-frame promos, split interactive benefits, giant type marquee with food cutout, location (paper note), review slider, editorial rows, FAQ, red visit CTA, brown footer with oversized yellow wordmark. Mobile: left brand + hamburger, stacked hero, product cards and panels. In the implementation, Gallery replaces blog, and a social-follow CTA replaces newsletter sign-up because the business does not have a supplied blog/newsletter service. Map replaces the unavailable reference-style shop interior image. No fictional offers or founder biography.

## Palette
Reported by the independent reference analysis, not measured via live CSS: cream #FFF1DC, page #FFF0E0, chocolate #4A2A17, text #4A2E17, tomato red #D2493A, butter yellow #F7D96B, muted coral #C87862, alternate red #CC4A3B. Additional derived card #F4E3CA and review #FFECAA. Dark pills use cream label and yellow arrow; hover is red, light button hover yellow. These hover values are design decisions, not verified source states.

## Typography
Reported reference typefaces: Mouse Memoirs and Geist (Google Fonts). Build uses those fonts, via CSS import, with local system fallbacks if offline. Headings 400, tight .83–.98 line-height and -0.015em letter-spacing. Hero 82–144px desktop, 49–75px mobile; section headings 48–80px desktop, around 44–48px mobile; body 16px/1.5; small labels 11–13px, navigation 12px/600 with .06em tracking; product headings 18px/600. Footer type scales to viewport. All numeric values approximate the reference visual hierarchy, not exact measured CSS.

## Layout
Max-width 1440px, desktop gutters 28px, cards gap 20px; 100px vertical section spacing, main panels radius 40–55px, product cards radius 25px. Tablet <=1024px reduces spacing and some grids; mobile <=767px uses 16px gutters, single-column product/story/promo/location and menu layouts, 2-column gallery and compact footer. The header stays in normal document flow with a mobile disclosure; exact original sticky/transparent behaviour could not be verified. A subtle scrolled shadow is included. Hero and promo masks are original SVG geometry, not copied source assets.

## Motion and interactions
Original CSS/vanilla JS: staggered hero sequence (.08–.4s delay, .8s duration), scroll reveal .7s with cubic-bezier(.22,1,.36,1), small scroll-linked hero image offset, 24s linear infinite marquee, 250–650ms button/image hover transitions, 400ms product/review entrance transitions, feature-list switches, FAQ disclosure and gallery dialog. Category switching supports keyboard arrows. Reduced-motion preference disables or minimises motion. No verified reference cursor effects or live easing/timing were available; these are approximations. No framework, copied proprietary code or build tooling.

## Data and assets
Business listing (matching address and phone, Google place ID ChIJ34oWLahHnDkRGcUgJDGYg08): 5.0 from 24 ratings; daily 17:00–23:59; two review excerpts, no invented author names. Source short Maps link: https://maps.app.goo.gl/rMQPdLpMVxoYjpFt6. Instagram: https://www.instagram.com/dessertonwheel01/. Direct social media access and download were blocked; use cropped product photos from supplied `menu ideas merged.pdf` and supplied `Dessert On Wheel IMG.jpg` logo. No video files or verified store interior shots were obtained. See ASSETS.md for provenance. Menu exactly matches 48 rows and INR rates in supplied `Dessert_On_Wheel_Menu (1).pdf`; prices are provisional. Product photos are representative where exact presentation cannot be verified. Opening hours and pricing should be confirmed by owner. External map embed and directions link are supplied; network-dependent services must be checked after deployment.

## Fidelity limits
Live rendered text and static screenshots were accessible, but no direct computed style inspection or motion recording could be completed. This is an original responsive recreation with approximate visual and behavioural fidelity, not a pixel-perfect clone. The supplied logo is intentionally retained. Layout and interactions are implemented for the four requested pages plus a GitHub Pages root 404. No original Deux photos, copy or source code are included.


## Version 3 update
Fraunces is used for all text including body, navigation, buttons and headings. The font is requested from Google Fonts; Georgia is the offline fallback. No font binary is distributed. The default hero is the supplied Waffle No BG(1).png (stacked chocolate waffles), converted to transparent WebP; Waffle Front(1).png is the secondary hero, accessible with the second selector. The scalloped cream panel is inline SVG. All previous content and assets remain included. Reference layout was checked against the supplied recording. The requested serif family intentionally differs from Deux’s condensed headline type.
