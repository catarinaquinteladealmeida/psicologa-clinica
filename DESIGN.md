---
name: Névoa da Serra
colors:
  mist: "#eef1ee"
  mist-2: "#e2e9e4"
  mist-3: "#d3ddd6"
  air: "#f8faf8"
  moss: "#4f6b5b"
  moss-deep: "#3c5446"
  ink: "#24302a"
  ink-soft: "#4a5a51"
  light: "#c7a46a"
  heather: "#b98aa0"
  on-moss: "#fbfcfb"
  glow: "#e8d9b8"
typography:
  display: { family: "Bricolage Grotesque (self-hosted, 'Bricolage')", weights: "300–500", tracking: "-0.02em" }
  text: { family: "Figtree (self-hosted)", size: "1.0625rem", lineHeight: 1.65 }
  h1: { size: "clamp(2.3rem, 1.4rem + 3.6vw, 4.25rem)", weight: 350, lineHeight: 1.04 }
  h2: { size: "clamp(1.8rem, 1.3rem + 1.8vw, 2.75rem)", weight: 400, lineHeight: 1.1 }
  h3: { size: "1.3rem", weight: 500 }
  price: { size: "clamp(3rem, 2.4rem + 2vw, 4rem)", weight: 300, numeric: tabular }
rounded:
  photo: "18px"
  pill: "999px"
spacing:
  gutter: "20px"
  container: "1140px"
  narrow: "760px"
  band: "clamp(64px, 9vw, 120px)"
components:
  btn: { bg: moss, fg: "#fff", height: "52px", radius: pill, weight: 600, hover: moss-deep }
  top-cta: { bg: moss, fg: on-moss, radius: pill, placement: "header, 760px and up" }
  go: { fg: moss-deep, weight: 600, icon: "WhatsApp outline 18px", use: "secondary WhatsApp link at decision points (after Como posso ajudar, under each price, with the modality pre-filled)" }
  dock: { bg: moss, fg: "#fff", height: "52px", radius: pill, position: "fixed bottom, phones only", appears: "after 45vh scroll" }
  plan: { price: display 300, separation: space }
  step: { marker: "38px circle, 1.5px light stroke, display numeral" }
  details: { separation: space, chevron: moss, summary: display 1.2rem }
  serra: { skyline: "Serra de Sintra seen from the east: Cruz Alta peak, Pena on the ridge", layers: "skyline mist-2 → flat foothills", placement: "hero and footer only" }
---

# Névoa da Serra

Morning mist over the Sintra hills. Light, calm, no dark theme (user-pinned). One real person, the practical facts early, one green action.

## Rules

- **Space and tone, not lines or cards.** Sections are separated by background bands (air ↔ mist); content groups by space. No divider rules, no filled cards, no shadows.
- **One action colour.** Moss is only for the WhatsApp action and focus. Links are moss-deep, underlined.
- **Warm light is a thread, not a fill.** `--light` appears on fact separators, step circles, and text selection. Never on text (fails contrast).
- **Heather** comes from the logo; reserved, not yet used in UI.
- **Logo:** the site uses the original `images/vectorial.svg` (Catarina prefers it to the 2026 refresh). The refresh lives in `brand/`, unused on the site (usage guide: https://claude.ai/artifact/LzggbEymUHr7uV65ZFEDiP). Line heather-deep `#946479` (3:1+ on every light ground), letters moss-deep `#3c5446`. `cqa-mark.svg` from 80px up; `cqa-mark-small.svg` (heavier line, simpler brain and hearts) from 48 to 80px, used in the footer; below 48px only `favicon.svg` / `apple-touch-icon.png` (the Q on a heather disc). Reverse versions (`*-reverse.svg`) for moss-deep grounds use line `#c095a9` (heather lifted to reach 3:1 on moss-deep) and letters on-moss. `cqa-lockup.svg` (small mark + name + role), `wordmark.svg` (name only), `wordmark-role.svg` (name + role), all text outlined (Bricolage 500, Figtree 450). `instagram-1080.png` for profile photos. Clear space: a quarter of the mark's width. The 2026 refresh of `images/vectorial.svg`: same line, brain, hearts and letters, ring text dropped, recoloured.
- **The serra** (`svg.serra`) is the real Sintra skyline (traced from a photo taken from the east: Cruz Alta, then Pena on the ridge). It appears twice: under the hero and rising into the footer. Never between other sections, never flipped, never a generic wave.
- **Motion:** the hero ridges rise and the portrait clears once on load, only under `prefers-reduced-motion: no-preference`. The phone dock fades in with a scroll timeline.
- **Photos are real** (Catarina, her consulting room). Never stock, never generated. No testimonials (OPP deontology).
