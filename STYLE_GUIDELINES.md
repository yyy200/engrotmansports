# Eng vs Rotman Sports style guidelines

## Basis and visual direction

Based on `public/index.html`, `public/styles.css`, the deployed site at https://engrotmansports.vercel.app/, and local desktop, tablet, and phone inspection on December 18, 2026. CSS values below describe the current implementation; recommendations describe how to extend it.

The site reads like a collegiate hockey event poster: a large crossed-sticks crest, bold slanted slab-serif headings, deep navy surfaces, red calls to action, and gold highlights. The ribbon within the existing logo connects the rivalry to the fundraising cause. Keep the tone energetic, friendly, and community-minded, with donations as the primary action and social follows as the secondary action.

## Colour system

Reuse the custom properties in `:root` rather than scattering duplicate hex values.

| Token | Value | Current role |
| --- | --- | --- |
| `--navy-deep` | `#020626` | Body/footer background, translucent nav base |
| `--navy` | `#08103d` | Main brand navy, follow section, dark text on light surfaces |
| `--navy-mid` | `#0b1650` | Engineering card top border |
| `--red` | `#c0143c` | Donation buttons, date ribbon, Rotman border, VS badge |
| `--red-hot` | `#e01a49` | Red button hover, rink centre line |
| `--gold` | `#fdc24c` | Kickers, social labels, nav “vs”, keyboard focus |
| `--white` | `#ffffff` | Primary text on dark sections, cards, outlines |
| `--ice` | `#eef3fa` | Matchup background |
| `--muted` | `#aab6cc` | Supporting text on navy, footer copy |
| `--line` | `rgba(255, 255, 255, 0.14)` | Subtle borders on dark surfaces |

Supporting colours currently include `#d6deec` for hero copy, `#33425e` for card body copy, and `#5b6b86` for faculty labels. The hero uses a radial glow from `#18236b` through navy to deep navy; the cause uses a 135-degree red gradient from `rgba(192,20,60,0.96)` to `rgba(130,8,38,0.96)`. Preserve these section-level contrasts. Check contrast when adding new combinations, particularly small gold or muted text.

## Typography

Both fonts are self-hosted with `font-display: swap`.

| Use | Current specification |
| --- | --- |
| Display (`--display`) | Alfa Slab One, weight 400; Rockwell/Georgia/serif fallbacks |
| Body (`--body`) | DM Sans variable font, weights 100–1000; system sans fallbacks |
| Body text | 17px, line-height 1.55 |
| Section titles | `clamp(2rem, 5vw, 3.2rem)`, line-height 1.05, uppercase, `skewX(-8deg)` |
| Team headings | `clamp(1.8rem, 3.6vw, 2.5rem)`, uppercase, left-origin `skewX(-8deg)` |
| Kickers | 0.8rem, weight 700, uppercase, 0.32em tracking, gold |
| Buttons | 0.95rem, weight 800, uppercase, 0.12em tracking |
| Faculty labels | 0.74rem, weight 700, uppercase, 0.16em tracking |

Use display type for short, emphatic headlines. Keep paragraphs in DM Sans with normal casing and comfortable line lengths. Uppercase is a visual treatment in CSS; keep underlying copy readable. Retain the hero image inside the single `h1` with its accessible brand text.

## Layout and rhythm

The current page flows through sticky navigation, hero, matchup, cause, social follow cards, and footer. Preserve a clear hierarchy between the event identity, the date, the cause, and the primary donation action.

- General sections use vertical padding `clamp(4rem, 9vw, 7rem)` and horizontal padding `clamp(1.25rem, 5vw, 3rem)`.
- The hero overrides padding to `4rem 1.25rem 5rem`, centres content, and uses `min-height: calc(100vh - 60px)` while allowing content to make it taller.
- Current maximum widths: hero inner 980px, hero logo 620px, hero copy 560px, matchup grid 1080px, cause inner 760px, cause copy 600px, follow grid 900px.
- Keep generous space between sections and tighter spacing within related text/action groups. Use existing `rem`, `em`, `clamp()`, and `min()` patterns rather than fixed page dimensions.
- Cards and buttons have square corners. Circles are reserved for the VS badge, social avatars, and rink faceoff decoration.

## Component patterns

### Navigation and hero

The nav is sticky at the top with `z-index: 10`, a translucent deep-navy background, 10px backdrop blur, and a subtle bottom border. It contains the compact logo/wordmark, social icons, and a small donation button.

The hero is centred around the original logo, with a gold kicker, ruled “Hockey Match” label, red date ribbon slanted by -9 degrees, supporting copy, and two CTAs. The rink lines and faceoff circle are low-opacity, noninteractive decoration behind the content. Preserve logo proportions and the existing restrained drop shadow; do not recreate the logo using text or substitute artwork.

### Buttons

Reuse `.btn` with `.btn-red`, `.btn-ghost`, `.btn-sm`, or `.btn-lg`. Base padding is `0.95em 1.6em` with a 2px border. Primary actions are solid red on dark surfaces; secondary actions use a white outline. In the red cause section, the donation button is white with red text and becomes navy with white text on hover.

Use direct, action-led labels such as “Donate to the cause”. Maintain a clear primary action when adding controls. Allow labels and CTA groups to wrap on narrow screens.

### Matchup and social cards

The matchup uses white cards on ice, an 8px top border in Engineering navy or Rotman red, and a soft downward shadow. Desktop has two team cards separated by a red circular VS badge. Keep team treatments balanced.

Social cards use a translucent white surface on navy, a subtle border, circular 60px avatars, gold uppercase network labels, readable handles, and a trailing arrow. Handles use `overflow-wrap: anywhere` to avoid long-text overflow. The entire card is a link.

### Footer and imagery

The footer returns to deep navy with muted, centred copy and a smaller permission line. Retain the University of Toronto Varsity Blues T leaf attribution and existing permitted artwork. Reuse the logo, avatar, and social preview assets under `public/img/`; preserve aspect ratios and explicit image dimensions. Keep decorative images empty-alt when an adjacent label already names the link.

## Responsive behaviour

The existing breakpoint is `@media (max-width: 760px)`:

| Element | Above 760px | At or below 760px |
| --- | --- | --- |
| Matchup | `1fr auto 1fr` grid | Single column, VS badge between cards |
| VS badge | 84px, 1.7rem text | 70px, 1.4rem text, centred |
| Follow grid | Two equal columns | Single column |
| Nav wordmark text | Visible | Hidden; logo and actions remain |
| Blue rink lines | 18% from each edge | 6% from each edge |

CTAs wrap through Flexbox at all widths. Logo width is `min(92vw, 620px)`; headings/date text scale through `clamp()`. Preserve these fluid behaviours. New content may need additional responsive rules; choose breakpoints based on where its layout stops working.

For UI changes, test 320px, 390px, 768px, and 1440px widths plus 760px/761px around the breakpoint. Inspect the whole page for clipping, overlaps, unexpected horizontal scrolling, and long-label wrapping; capture phone, tablet, and desktop evidence. Local baseline inspection at 390px, 768px, and 1440px showed no document-wide horizontal overflow. This is baseline evidence, not a substitute for testing later changes.

## Interaction and accessibility

Hover lifts buttons and social cards by 2px with 0.15-second transitions. Red buttons brighten; ghost buttons invert to white/navy; social cards gain surface and border contrast. Keyboard focus uses a 3px gold outline with a 3px offset. Keep focus visible on every added interactive element.

The existing reduced-motion query disables smooth scrolling, transitions, and hover translation. Extend it when adding motion. Preserve semantic section labels, heading order, accessible social-link names, and decorative `aria-hidden` rink elements. Use anchors for navigation and buttons for actions. New external links that open a tab should retain `rel="noopener"` and a meaningful accessible name.

## Voice and content

Use concise, welcoming event copy with light faculty rivalry: “settle it on the ice” and “more than bragging rights” reflect the current voice. Keep the Canadian Cancer Society prominent and spell its name correctly. Use the established Eng vs Rotman Sports identity, Engineering/Skule™ and Rotman names, and existing approved links.

The source currently says “Coming March 2027”; date, rink, rosters, and ticket details are still presented as forthcoming on socials. Verify organiser-approved details before replacing placeholders or publishing new fundraising claims. Preserve metadata and social preview consistency when event copy changes.

## Extending the design

Reuse the palette, local fonts, button variants, card structure, and spacing rhythm. Add semantic component classes and narrowly scoped CSS alongside the related section. Keep full-width colour blocks and concise content as the main organising devices. Avoid introducing unrelated fonts, a new rounded-card system, decorative motion, or heavy dependencies unless the user requests a new direction.
