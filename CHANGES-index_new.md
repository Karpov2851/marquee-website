# Change tracker: `index_new.html`

Review aid for the lead-gen redesign. Source of requirements: `../edits.md`.
This branch ships the redesign as `index.html` (renamed from `index_new.html`, which is how the changes were built). The previous `index.html` stays in git history and on `main`.
All new CSS is additive (inline `<style>` in the head of `index_new.html`, scoped to `.v2` or new class names). No existing selector in `scss/` or `css/main.css` was changed.

Status: Done / Needs input / Open question

## Brief items

| # | Item (edits.md) | Status | What changed |
|---|---|---|---|
| G1 | Rename to "Marquee Sites" | Done (see notes) | `<title>`, meta description (now "Thane web design studio"), hero label ("Thane"), ticker (x2), footer watermark, footer copyright, footer logo alt. Testimonial credits left as-is (they name the client company). |
| G2 | No WhatsApp / phone displayed | Done | All `wa.me`, `tel:` and `mailto:` links removed. Old WhatsApp form handler (`_form`, `#msf`, `window.open`) deleted. |
| G3 | No italics in headlines | Done | `.v2 .ws { font-style: normal }` (the only italic headline rule is `.ws` in `_hero.scss`). The pricing terms line still uses `<b><i>`. It is body copy, not a headline. |
| 1 | Hero | Done | Nav, mobile menu, `_nav` and `_menu` JS removed. See Our Work and WhatsApp Us buttons removed. New headline copy and 12+/4wk/30d stats kept. Form shown inline on the right, stacking below the text at 900px and under. |
| Form | Reusable lead form | Done | Fields: Name, Email Id, Current Website (optional), Phone Number, Company Name. Netlify Forms (`name="marquee-lead"`, `data-netlify`, `form-name`, honeypot). Validated with `reportValidity()`, posted via `fetch`, with sending, success and error states. One `_leadForms()` handler serves every `form.lead-form`. Used in hero, pop-up and contact band (ids suffixed `-m` and `-c` to stay unique). |
| 2 | Trusted by | Done (text placeholders) | New section under the hero, 4-column grid, 2 columns at 900px and under, dark tokens (`--surface`, `--border`, 18px radius). The 8 cells carry the client names from `../brand_logo.png` as text wordmarks. Swap for real logo images later. |
| 3 | Work | Changed from "keep as-is" on request | Same 8 clients as Trusted by (Ironix, Leopaw, Pawrti, Spacebot, Superior Yield, TradeSync, Trak Racer, Wealthify), numbered 01-08. Website preview is an empty 16:10 placeholder (`.v2 .wph`). Descriptions, tags and "Visit site" links removed. The 4 original client cards (Swasya, Homepick, iCare, Anvion) are gone from this file. |
| 4 | Scroll pop-up | Done | `#lf-modal` with the same form. Opens once per session (`sessionStorage`) on whichever comes first: the visitor's 2nd scroll gesture (scroll bursts separated by a 400ms pause), or 5 seconds on the page (timer pauses while the tab is hidden). Skipped if the visitor is already typing in an on-page form. Constants (`DELAY`, `GESTURES`, `PAUSE`) sit at the top of `_popup()`. Fade-in respects `prefers-reduced-motion`. Dismiss by close button, backdrop or Esc. Focus moves into the form and returns on close, Tab is trapped, body scroll locked. |
| 5 | Testimonials marquee | Done | Section moved to directly after Work. Continuous left-to-right CSS animation, pauses on hover, single row at all widths. Same 3 testimonials (cards duplicated for a seamless loop, the copy is `aria-hidden`). `prefers-reduced-motion` turns the animation off and allows horizontal scroll. |
| 6 | Services / Process | Untouched | |
| 7 | Pricing | Done (see notes) | Static "Starting at ₹9,999", Dynamic "Starting at ₹14,000". CTAs now link to `#contact` instead of WhatsApp. Heading changed to "Industry's Best Pricing." "Stattic" typo was not present in the file. |
| 8 | Contact / CTA band | Done | Old "Ready to build something real?" band repurposed as `#contact`, placed after pricing. New headline, form on the left, business address on the right (stacks form above address at 900px and under). Old `#contact` section with WhatsApp, Call and Email cards deleted. |
| 9 | Footer | Done | Brand renamed. No phone or WhatsApp links existed in the footer. Nav link to `#contact` still works. |

## Decisions to confirm in review

1. **Pricing heading.** The brief names the section "Industry's Best Pricing." The existing heading was "Straightforward pricing." I applied the new heading. Revert if the brief was only naming the section.
2. **Feature rows that mention WhatsApp.** "WhatsApp, Call & Maps integration" (both pricing cards) and the Services copy describe what we build for the client's own site, so I left them. They are not contact paths on this site.
3. **Header logo image** (`assets/ba322608...jpg`) is the old Marquee Social logo. Alt text was renamed, but the image itself needs a new asset if the logo says "Social".
4. **Footer address.** The address is shown in the contact band only, not repeated in the footer.
5. **Original 4 clients** removed from Work. Say if they should come back (e.g. as cards 09-12).
6. **Pricing terms line** still says "Domain & hosting ~INR 3,000-5,500/year". Only the two package prices were in scope.

## Open items before merge

- Real logo images for Trusted by, and real screenshots, descriptions and links for Work cards.
- Confirm Netlify detects the forms on first deploy (the page is rendered by the `<x-dc>` runtime). Set up the email notification in Netlify (Site settings, Forms).
- Move the inline `<style>` additions into `scss/` partials when the design settles (project convention), then `npm run build`.
- Decide how `index_new.html` replaces `index.html` (rename or deploy as is).
- Commit and push (not done).

## Verification log

- No `wa.me`, `tel:`, `mailto:`, "Marquee Social", "Mumbai", "INR x/y": none found (`grep`).
- No duplicate element ids. `div`, `section`, `form` tags balance.
- Prices read ₹9,999 and ₹14,000.
- Visual check in headless Chrome (WebGL off, reveal animations forced visible):
  - 1440px: hero, Trusted by, Work, testimonials, pricing, contact band and pop-up all render as intended.
  - 390px: Trusted by is 2 columns, and the contact band stacks form above address. Band headline size reduced on mobile after the check.
  - Not checked: the testimonial animation in motion, a real form submit (needs Netlify), light theme (the site has no light theme). The pop-up triggers are covered in the 2026-12-02 session below.
- Hero headline size reduced to `clamp(32px, 3.5vw, 60px)` (was 4.4vw) so "Websites made" stays on one line beside the form.

## Session notes

### 2026-12-02: pop-up triggers

Requirement: show the lead form as a pop-up when the visitor scrolls twice, or has been on the page for 5 seconds.

- **Changed** (`index.html`, uncommitted on `feature/lead-gen-redesign`): rewrote `_popup()`. The old trigger (`#work` scrolled above the viewport) is gone.
  - Opens on whichever comes first: the 2nd scroll gesture, or 5s on the page.
  - A gesture is a scroll burst separated from the previous one by a 400ms pause. Constants `DELAY` (5000), `GESTURES` (2) and `PAUSE` (400) are at the top of `_popup()`.
  - The timer is deferred while the tab is hidden. Neither trigger fires while the visitor is focused in an on-page form (hero or contact band).
  - Once per session (`sessionStorage` key `ms-lead-popup`), set when it opens.
  - Added a fade-in (`lf-fade`, `lf-in` keyframes, inline `<style>`) that is off under `prefers-reduced-motion`. Close, focus trap and body-scroll lock are unchanged.
- **Verified** (headless Chrome via `playwright-core`, system `google-chrome`):
  - Timer opens at about 5.9s on the page clock (about 0.9s runtime mount plus 5s).
  - One continuous 12-step scroll does not open it. A second gesture after a pause does.
  - Focus lands in the Name field, Esc and the close button close it, and body scroll unlocks.
  - A reload keeps it suppressed. Typing in the hero form blocks both triggers.
  - At 375px the box fits the viewport and scrolls inside itself. No console errors.
- **Testing caveat:** with WebGL on, headless Chrome renders the hero shader in software at about 1fps, so scroll events arrive about once a second and the 400ms gesture rule misreads them. Disable WebGL in the test (`HTMLCanvasElement.prototype.getContext = () => null`, which the page handles) before testing scroll triggers. Scripts were scratch files and are not in the repo.

### Resume here

1. **Commit** the pop-up change (`index.html`, this file). Nothing from this session is committed. The branch is in sync with `origin` up to `2817513`.
2. **Decide on the open product questions** (defaults used so far are in brackets):
   - Does a once-per-session reminder suit, or should it be once ever (`localStorage`)? [session]
   - Is a 400ms pause the right definition of "scrolls twice"? The alternative is two screens' worth of scrolling. [gesture count]
   - Should the pop-up carry a shorter form than the hero form? [same five fields]
3. **Open items before merge** are in the list above (real logos and Work screenshots, Netlify forms and email notification, moving inline styles into `scss/`, push and PR).
4. **Smaller follow-ups:** the 5s timer starts at runtime mount, not at navigation start. The pop-up has no analytics hook yet, which would matter once Google Analytics is added.
