# Task2: Update the design

## Goal
Make a personal website to share personal projects and post blogs


## Requirements
1. Home page with link to resume and other socials
 - github: https://github.com/chiragraokv/
 - linkedin: www.linkedin.com/in/chirag-rao-kv-72484624b
2. should be able to navigate to blogs and research discussion 
3. Resume is pointing to a google drive link
4. tagline : Learning how intelligence works.


## Design choice
Fonts

Space Mono: every line of text on the vision board (the title bar, commands, headline, notes). It's the only font used in the design.
Colours

On the vision board:

black background: #0A0A0A
panel: #131313
title bar: #1C1C1C
divider: #2A2A2A
muted grey text: #7A7A7A
light text: #EDEDED
orange accent: #FF6A13
default black: #000000 (stored in the board's data but not visible on the page)

Layout, top to bottom (x, y from top-left, px)
1. Window frame at 56,56, 704×944, with the title bar across its top 44px.
   Title "~/garden-observatory — bash" in muted grey at 84,66; a small orange dot at the top right.
2. Command block at 88,140: "$ cat sky_and_soil.md" in orange bold,
   then three light-grey lines beginning "> ".
3. Nebula picture at 500,118, 228×150, a pixel-art orange nebula with white stars.
4. Pixel crescent moon at 636,296, 80×104.
5. Headline at 88,300, 56px bold, two lines: "Tend the soil," in light grey,
   "watch the sky." in orange.
6. Subtitle at 88,470, 18px muted: "// gardening and astronomy, one terminal".
7. Divider at y=520, from x=88 to x=728.
8. Sky log at 88,544: "$ ./sky --tonight" in muted grey 18px,
   then three light lines (moon, beds, orbit), 20px.
9. Garden check at 88,700: "$ ./garden --check" muted, then soil in light,
   then "status   ready ✓" in orange bold.
10. Orange tile at 556,620, 160×160, rounded 12px, holding a pixel potted plant at 588,640, 95.5×120.
11. Pixel stars: small 6px plus-shaped sprites in white and orange, scattered in the empty space. Keep them off all text.
12. Prompt "$ " in orange bold at 88,890, with a 14×24 orange block cursor at 112,894.

Rules
- Keep everything pixelated: the nebula, moon, stars and plant are pixel art.
- Keep the content clear of the text; no element overlaps a line of copy.
- Placeholder copy (the commands and sky/garden readings) can be replaced with real content, but keep the same structure and sizes.
- use images under /assets/*

## Workflow
1. Inspect the relevant code, tests, and project documentation.
2. Identify the implementation approach and any important risks.
3. Implement the smallest complete solution.
4. Add or update tests for the new behavior and relevant edge cases.
5. Run the appropriate tests, linters, and type checks.
6. Review the diff for regressions, unrelated changes, and incomplete requirements.

If a major ambiguity or architectural decision could materially affect the result, ask before proceeding. Otherwise, make reasonable assumptions and state them.

## Acceptance criteria
- Design choice alogned
- easy customisation by user 
- Good doccumentation
- working github pages

## Final report
Summarize:
- What changed and why.
- Important implementation decisions.
- Tests and commands actually run, with their results.
- Known limitations or unresolved issues.