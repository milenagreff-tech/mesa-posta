# Codex task: Instagram carousel — Post #1

Implement the approved five-slide Instagram carousel as real, separate image files in this repository.

## Required output
- Five independent image files, in publication order, each exactly **1080 × 1350 px (4:5)**.
- Put them in `public/instagram/post-01/` named `slide-01.jpg` ... `slide-05.jpg`.
- Include an editable source file (prefer HTML/CSS with SVG or a small script) and a short README with the export command and slide order.
- Add a contact sheet only as an optional preview; it must not replace the five individual images.
- Validate each image's actual dimensions and ensure text is not clipped or illegible.
- Keep all changes isolated to carousel assets/source/docs. Do not change the live landing page or its existing styles, copy, scripts, or tracking.

## Brand direction
- Paper background: `#F5F1E8`.
- Ink typography: `#0B0B0C`.
- Single accent pink: `#FF5DA2`, with black text over it.
- Turquoise brand detail on the last slide: `#0A6B65`.
- Fonts: Bricolage Grotesque for large titles, DM Sans for supporting copy, JetBrains Mono for `@MILENA.IA.BR`. Load from Google Fonts only if the environment allows; otherwise choose close local/system fallbacks.
- Visual language: editorial, refined, minimal, lots of whitespace, generous margins (at least 90 px on left/right), consistent alignment and handle position.
- Réveillon table setting photo styling: champagne flutes, subtle sparkling wine, white flowers, candlelight, elegant plates, folded linen napkins, warm bokeh. Keep visual treatment consistent across all five slides. Avoid kitsch, clip-art, party hats, confetti overload, or overcrowded table props.
- Use generated or locally available imagery only when actually available. Do not insert broken image links, fake photo assets, or claim an image was generated if it was not. If image generation is unavailable, use tasteful vector/gradient styling and document this limitation.
- Do not reproduce the prior contact-sheet image as a full slide. Design every slide independently in 4:5 portrait.

## Exact copy (preserve accents and punctuation)
1. `Ninguém serve o jantar antes da mesa.`
   - Main title, with a single pink highlight bar behind `antes da mesa.`
2. `Mas muita empresa compra o chatbot antes de saber o que ele vai responder.`
   - Emphasize `o que ele vai responder.` with the pink highlight bar.
3. `A mesa é entender:`
   - Three short points: `quem chega`, `o que pergunta`, `onde desiste`.
   - Use small sparkle markers.
4. `O jantar é a ferramenta:`
   - `chatbot, CRM, tráfego.`
   - `Ferramenta boa em mesa bagunçada só faz a bagunça chegar mais rápido.`
5. `Antes de servir, arrume a mesa.`
   - `Estratégia antes da execução.`
   - One CTA only: `Agende sua Mesa Posta`.
   - URL: `mesaposta.milena.ia.br`.
   - Wordmark: `Milena` in ink + `IA` in turquoise.

## Footer / identity
- Show `@MILENA.IA.BR` on each slide in JetBrains Mono-style uppercase.
- Add slide numbering `1/5` through `5/5` subtly in the upper-right corner.
- No CTA or URL on slides 1–4.
- Do not add extra URLs, logos, watermarks, or unrelated copy.

## Implementation and QA
1. Inspect the repository structure and existing package scripts before choosing the implementation.
2. Build the five compositions from shared design tokens/components while preserving each slide's unique layout.
3. Export individual files at the exact required size.
4. Run the exporter and verify dimensions with an image inspection tool (e.g. ImageMagick identify or Python Pillow).
5. Check all text visually for line breaks, safe margins, accents and correct slide numbering.
6. Report exact output paths, commands run, validation results, and any image-generation limitation.

The detailed task was also recorded in GitHub issue #1: https://github.com/milenagreff-tech/mesa-posta/issues/1
