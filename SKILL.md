---
name: ecnu-ppt-style
description: Use this skill when the user wants a PowerPoint or slide deck in the visual style of East China Normal University (ECNU / 华东师范大学), mentions 华东师范大学、ECNU、师大红、校级汇报、高校风格、校园宣讲风格, or wants a formal academic PPT based on the bundled ECNU templates. Prefer editing from the bundled PPTX templates instead of creating slides from scratch.
---

# ECNU PPT Style

Use this skill to generate or revise PPTs that should look like the ECNU templates bundled with this skill.

## Workflow

1. Start from a bundled template in `assets/templates/`, not from a blank deck.
2. Pick the closest template family and cover variant. See `references/template-map.md`.
3. Keep the geometric language, spacing, footer/header system, and the ECNU red-gray palette.
4. Replace placeholder content cleanly. Do not leave template sample text, sample charts, or sample tables in the output.
5. If fonts are unavailable on the current machine, preserve layout, weight contrast, and color usage first; font substitution is secondary.

## Non-Negotiable Style Rules

- Slide size stays `16:9`.
- Overall tone is formal, academic, restrained, and institutional.
- Primary brand red is `#A51E36`.
- Main body text uses dark gray `#555759` or medium gray `#6C6E70`, not pure black.
- Use large white or very light gray negative space. Do not fill the page edge-to-edge with content.
- Use red only as an anchor color: cover block, section emphasis, key labels, small accents, and selective rules/shapes.
- Prefer left-aligned content blocks. Avoid center-aligning dense text.
- Preserve the top-left section label and top-right page number pattern on inner slides when the chosen template has it.
- Preserve the cover-page bilingual and institutional feel. English subtitle plus Chinese main title is acceptable when content supports it.
- Keep imagery clean and editorial. Avoid cartoonish icons, glassmorphism, neon gradients, or consumer-app styling.

## Template Choice

- For a conservative, standard school-report look, start with `版面2-PPT2-白色.pptx`.
- For a slightly denser, centered-title look, start with `版面1-PPT2-白色.pptx`.
- For a strong ceremonial or announcement cover, start with `版面1-PPT1-师大红.pptx`.
- For decks that need a photographic opening, choose one of `PPT9` to `PPT12` in the matching `版面1` or `版面2` family.
- When the user does not care which one to use, default to `版面2-PPT2-白色.pptx`.

## Layout Guidance

Common built-in layout types are:

- cover / title slide
- section header
- title + content
- two-column content
- comparison
- title only
- blank
- content + caption
- image + title
- closing / thanks

When adding new slides, mimic an existing slide from the same template family instead of inventing a new layout language.

## Fonts

Observed template fonts include:

- Chinese: `兰亭黑-简 中黑`, `兰亭黑-简 纤黑`, `方正兰亭细黑_GBK`
- English: `Gotham Bold`, `Gotham Rounded Book`, `Geometria-Italic`, `Geometria-Medium`

Fallback rule if these fonts are missing:

- Chinese fallback: `Microsoft YaHei` or another clean sans-serif
- English fallback: a clean sans-serif with clear weight contrast
- Keep hierarchy similar: bold title, lighter body, italic/smaller auxiliary text where the template uses it

## Read These References

- Read `references/template-map.md` before choosing a template.
- Read `references/style-guide.md` before editing or generating slides.
- Read `references/analysis.md` only if you need to understand how the bundled templates were derived or compared.

