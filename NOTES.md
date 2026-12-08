# GIA Bridals: sample website notes

## Business (verified facts only)
- GIA Bridals, luxury handcrafted wedding gowns, Port Harcourt, Nigeria
- Address: Suite 5, Menji Plaza, 79 Tombia Street, New GRA, Port Harcourt 500272, Rivers State
- Phone: 0803 672 9036
- Email: info@giabridals.com
- Instagram: @giabridals, TikTok: @giabridals
- WhatsApp: wa.me/2348036729036 (published on the business's own site)
- Services verified on the business's own site: bespoke, custom and rental gowns; free consultation, in person in Port Harcourt or virtual via video call for brides outside Port Harcourt and international clients; worldwide shipping with full tracking
- Gown styles named in the business's own gallery: lace mermaid gown, off-shoulder crystal ball gown, cathedral train, halter draped gown with detachable overskirt, beaded lace long-sleeve mermaid gown, illusion long-sleeve lace gown, pleated ball gown, off-shoulder garden gown, high-neck beaded sheath gown, cathedral-length veil
- The Gia Bridals Promise, quoted verbatim from the business's own site: "Every gown we craft is a love letter, sewn bead by bead, stitch by stitch, until it becomes the most important dress you will ever wear."
- Sizing: "Our sizing follows everyday street sizing, the size you wear day to day is the size you book, without the guesswork bridal labels are known for." Bespoke and custom orders work from the bride's exact measurements.
- Lead time: order at least 4 to 6 months before the wedding day for bespoke and custom gowns. Rush orders may be available.
- Rentals: typically available for 3 to 5 days, a refundable damage deposit is required, minor alterations can be arranged, returns must be clean and undamaged. A gown is reserved with a deposit.
- Reviews published on the business's own site, via Google: Anruchi Peter, 5 stars, "One of the best bridal shops in Port Harcourt. Friendly staff, affordable, lovely designs!"; Eyisiogak Amandalynn Karibo, 4 stars, "A bridal shop for luxury and custom-made bridal gowns."; Taru TV, 5 stars, "Always a home for me, amazing place."
- Booking gap the sample is built around: appointments are booked by phone or WhatsApp and a free consultation, with no online booking calendar or online deposit payment flow, even though the site says a gown is reserved with a deposit. This sample adds the booking system the business is missing.
- Sources checked 2026-12-08: https://giabridals.com (live site, read in full)

## Archetype
F4 Full-Screen Chapters (Lookbook), from ~/workspace/brainstorm/FORMAT-LIBRARY.md. Every section is exactly one viewport, scroll-snapped like slides in a lookbook: one gown, one huge photo, one line of copy per screen. Dot navigation on the side, keyboard friendly. The booking chapter is the final slide.

## References studied (2026-12-08)
1. Vero studio, Animorio case study (Awwwards Site of the Day, 8 August 2026), a New York studio that turns a wedding dress into a sculpture: https://animorio.com/en/journal/vero-studio-how-its-made/ . Took from it the one sentence per screen discipline, the restrained palette with one accent, and the typography game of upright capitals against lowercase italic.
2. Avolin, Awwwards Market fashion template with a dedicated bridal collection layout: https://www.awwwards.com/market/product_69a685608bdf1003672601 (listed as http://www.awwwards.com:8080/market/product_69a685608bdf1003672601 in search results). Took from it the editorial sections, curated collection displays and a dedicated premium bridal category layout.
3. Diva Boutique, Framer Gallery bridal site: https://www.framer.com/community/gallery/diva-boutique/ . Took from it the lookbook chapter structure, expressive typography with editorial layouts, and intimate visual storytelling around the fitting experience.
- Note: godly.website now redirects to recent.design (the gallery rebranded as Recent). The references above were used instead. Jiro was not used; it is paid.

## One big idea
Something blue. In bridal tradition the bride carries something old, something new, something borrowed and something blue. This lookbook is the something blue: a dusty blue thread runs through every chapter, from the accent colour to the final booking slide, where the bride claims her something blue by booking the consultation. Each chapter is one gown and one line, like turning the pages of a lookbook.

## Palette
One palette, one accent, chosen to differ from recent samples (deep teal/sand/brass, charcoal/champagne, warm clay/cream/deep green, sage/ivory/plum, warm white/teal/coral, midnight green/brass, jade/ivory, black/warm white/signal orange, porcelain/deep plum, warm paper/ink/ultramarine, deep burgundy/cream/brass, warm paper/ink/oxblood, ink navy/warm white/buoy red, pale lilac grey/charcoal/soft rose) and from the Balmoral sample built the same day (plum charcoal, blush, chartreuse):
- Warm ivory #FAF7F2 (page background, light chapters)
- Deep espresso ink #231F1C (text, dark chapters)
- Dusty steel blue accent #5B7A99 (the one accent, the something blue: tags, buttons, dots, italic display words)
- Soft blush #EFE4DA (promise and booking chapters)
- Muted warm grey #7A6F66 (secondary text)
- Hairline 1px borders, soft 18px radii, quiet shadows, no hard offset shadows.

## Type pairing
- Display: Cormorant Garamond, with italic used for the emotional words ("deserves", "mermaid", "journey"). Chosen for the bridal editorial feel the Vero reference uses.
- Body and labels: Jost, light weight for copy, semibold for labels and buttons. The geometric sans keeps the serif display readable at small sizes.

## Motion
Motion floor (runs on load, no scroll or hover needed):
- Timed crossfade cycle on the cover photo (14s ease-in-out infinite, two images alternating every 7s).
- Continuous scrolling marquee strip under the cover (26s linear infinite), content duplicated in JS for a seamless loop.
- Floating "Free Consultation" badge (3.8s ease-in-out infinite).
Plus, at least three visible effects from the standard: card image zoom on hover (collection cards scale 1.06, gown chapter photos scale 1.04), button shine sweep plus 0.96 press, smooth FAQ opening (grid-template-rows animation), gentle parallax on the gown and fit chapter photos via GSAP ScrollTrigger.
- GSAP 3.12.5 + ScrollTrigger via jsdelivr CDN, used only for the parallax and gentle heading reveals. Initial animation states are set in JS only (gsap.fromTo), so content stays visible if the CDN fails. prefers-reduced-motion fully respected: CSS loops stop, the crossfade settles on one photo, GSAP is skipped, smooth scroll becomes instant, scroll snap is disabled.
- Finishing pass: better-ui and better-motion numerical rules applied as polish only: press scale 0.96 on every button over 150ms ease-out, enter 300ms ease-out with 12px translateY, exits 150ms, hover styles gated behind @media (hover: hover), 1px image outlines in oklch black/white 10 percent.

## Booking flow
Shaped to the archetype: the booking chapter is the final slide of the lookbook.
- Consultation type picker (in person in Port Harcourt, or virtual video call), gown style picker (the six chapter styles plus the two rental styles, plus "Not sure yet, advise me"), wedding date picker and preferred appointment date picker (past dates blocked).
- Name and phone (required), optional notes about the dream dress.
- Running summary panel beside the form, updated live as choices change.
- Route: the business's own site publishes a WhatsApp link and the phone 0803 672 9036, so WhatsApp is the route, as the task directs. Submitting composes a WhatsApp message to wa.me/2348036729036 with the full booking and opens it, and shows the booking reference on screen in the confirmation panel.
- Booking reference format: GIA-YYMMDD-XXXX (for example GIA-261208-4821), four random digits, generated on submit.
- Email info@giabridals.com is shown in the Visit section as a contact route, not as the booking route.
- "Reserve this style" on any gown chapter or collection card preselects that style in the form and scrolls to the final chapter.

## Honesty notes
- No prices invented anywhere. Every gown says "Confirm price on WhatsApp", and the summary notes that the deposit amount is confirmed on WhatsApp. The site says a gown is reserved with a deposit but publishes no amount, so no amount is stated.
- The three reviews in the Kind Words chapter are the real Google reviews published on the business's own site, quoted verbatim with the reviewer's name and star rating. No other testimonial is invented.
- The promise quote is verbatim from the business's own site.
- Sizing, lead time, rental terms, shipping and virtual consultation details are all taken from the business's own FAQ, in its own wording where quoted.
- No opening hours invented: none are published on the site, so none are stated.
- No staff names: no individual is named on the business's site, so the form offers no stylist picker by name.
- Photos are generic Unsplash bridal and wedding photos, all verified returning HTTP 200 on 2026-12-08, captioned in the footer as illustrative stock images, not photos of Gia gowns.
- The two rental cards in the collection index (Rental ball gown, Rental mermaid) are presented as rental styles from the business's rental collection, which the site confirms exists, not as named styles from the gallery.
- Footer credit: "Sample website built by Villesage" as plain text, no link.
- No em dashes or en dashes anywhere in the copy.

## Sample v2 checklist
- Sticky nav (fixed, turns solid on scroll) and working mobile menu: yes.
- Service filter tabs that work (All, Mermaid, Ball gown, Sheath, Bespoke, Rental): yes, filtering the collection index grid.
- Working FAQ accordion (one open at a time, aria-expanded): yes.
- Booking form that composes a message: yes, WhatsApp with reference.
- Floating contact button: yes, WhatsApp button bottom right.
- Testimonials/reviews sections: yes, the three real Google reviews from the business's own site.
- Scroll animations: yes, scroll-snapped chapters, GSAP parallax and reveals, IntersectionObserver reveals.
- Mobile menu: yes.
- Meta and OG tags: yes, plus theme color and inline SVG favicon.
- Single self-contained index.html, only external requests are Google Fonts, Unsplash images and the GSAP CDN.

## Deploy
- Repo: https://github.com/Icesage101/gia-bridals-sample
- Live: https://icesage101.github.io/gia-bridals-sample/
