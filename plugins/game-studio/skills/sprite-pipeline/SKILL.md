---
name: sprite-pipeline
description: Generate and normalize 2D sprite animations. Use when the user asks for production sprite sheets from concept art, full-strip generation from approved source frames, consistent anchor and scale normalization, or preview assets for browser-game animation.
---

# Sprite Pipeline

## Overview

Use this skill for 2D sprite generation and normalization. This workflow separates concept art from production sprite sheets, then anchors animation around one approved character design and a whole-strip generation pass because frame-by-frame generation drifts too easily.

This skill is 2D-specific. If the request is for 3D characters, meshes, or materials, route back through `../game-studio/SKILL.md`.

## Core Workflow

1. Establish the art direction first.
   - Use a concept board or key art to define the world, palette, silhouette, costume, and mood.
   - Treat concept boards, backdrops, and busy scene images as references, not extraction sources for final sprites.
2. Approve one character design or seed pose.
   - The approved seed should reflect the right silhouette, palette, costume, proportions, and facing direction.
3. Generate a dedicated production sprite sheet from that approved design.
   - Use a transparent background or a flat chroma key color that is not present in the character palette, such as `#ff00ff`.
   - Ask for a clean grid or strip with one complete character per slot, generous padding, centered/bottom-aligned poses, no labels, no scenery, no effects crossing cell boundaries, and no cropped limbs.
   - Reject sheets with overlapping poses, off-center framing, cutoffs, transparent holes, or adjacent-frame bleed before extraction.
4. Preserve the raw generated sheet and run pre-normalization checks before slicing.
   - Verify the image dimensions divide cleanly by the requested rows and columns.
   - Verify it has a usable alpha channel, or that the chroma-key background is flat enough to remove cleanly.
   - Reject direct engine use if the raw sheet has non-divisible grid dimensions, no alpha, uneven chroma key, excessive palette drift, or baked labels/borders.
   - Keep raw-source verdicts separate from normalized-sheet verdicts in reports; a plausible-looking raw sheet can still be unusable for production.
5. If starting from an existing shipped frame, build a larger transparent reference canvas around it.
   - Use `../../scripts/build_sprite_edit_canvas.py`.
6. Ask for the full animation strip in one edit request.
   - Do not generate each frame independently unless the user explicitly accepts lower consistency.
7. Normalize the result into fixed-size game frames.
   - Use `../../scripts/normalize_sprite_strip.py`.
   - Use one shared scale across the whole strip.
   - Align frames with one shared anchor, typically bottom-center.
8. Optionally lock frame 01 back to the shipped seed frame.
   - Do this when the animation should begin from the exact idle or base pose already in game.
9. Run automated production-readiness checks on the normalized output.
   - Check fixed frame size, frame count, alpha, transparent corners, padding, palette membership, bounding boxes, baseline drift, center drift, and naming.
   - Treat low padding, accidental partial alpha, unknown colors, frame-size mismatch, and grounded baseline drift as blockers unless the project intentionally allows them.
10. Render preview sheets and inspect the animation in-engine before approving it.
   - Use `../../scripts/render_sprite_preview_sheet.py`.
   - Inspect transparent sprites over a checkerboard or high-contrast background, with grid/bounds visible, not only on the normal game background.
   - Verify live game screenshots at gameplay scale and zoomed-in crop scale for critical sprites such as the player.

## Prompting Rules

Always preserve these invariants in the prompt:

- same character
- same facing direction
- same palette family
- same silhouette family
- same readable face or key features
- same outfit proportions
- transparent background
- exact frame count and slot layout

Always ask for:

- one strip at once
- a transparent canvas or a single flat chroma key background color that does not appear in the sprite
- complete characters centered in each frame slot with consistent feet or anchor position
- enough empty padding that jumps, runs, capes, hair, weapons, and effects do not touch slot edges
- no scenery, labels, poster composition, cell borders baked into the art, or dramatic lighting that changes by frame
- crisp pixel-art clusters for pixel work
- production asset tone, not concept art

## Using Image Generation

For live asset generation or edits, use the installed `imagegen` skill in this workspace. This skill defines the game-specific process; `imagegen` handles the API-backed generation or edit execution.

## Script Recipes

Create a reference canvas:

```bash
python3 scripts/build_sprite_edit_canvas.py \
  --seed output/sprites/idle-01.png \
  --out output/sprites/hurt-edit-canvas.png \
  --frames 4 \
  --slot-size 256 \
  --canvas-size 1024
```

Normalize a raw strip:

```bash
python3 scripts/normalize_sprite_strip.py \
  --input output/sprites/hurt-raw.png \
  --out-dir output/sprites/hurt \
  --frames 4 \
  --frame-size 64 \
  --anchor output/sprites/idle-01.png \
  --lock-frame1
```

Render a preview sheet:

```bash
python3 scripts/render_sprite_preview_sheet.py \
  --frames-dir output/sprites/hurt \
  --out output/sprites/hurt-preview.png \
  --columns 4
```

## Quality Gates

- raw source sheet is preserved separately from normalized production sheets
- requested sheet dimensions divide cleanly into the expected rows and columns before slicing
- source transparency is usable: native alpha, or flat chroma key that can be removed without fringe or holes
- normalized sheets have one fixed frame size and frame count that match the manifest or engine config
- transparent corners and hard alpha are preserved for pixel-art sheets unless the project intentionally uses soft alpha
- proportions stay stable across frames
- frame-to-frame size does not drift
- action reads clearly at game scale
- transparency is preserved
- no unintended transparent holes appear inside the character silhouette
- no source-sheet cell has cropped limbs, off-canvas pixels, pose overlap, or adjacent-frame bleed
- chroma-key backgrounds are a distinct flat color and key cleanly without removing intended sprite colors
- opaque colors stay within the expected palette for limited-palette pixel art
- each frame has enough padding for weapons, hair, capes, jump arcs, and attack effects
- grounded animations keep a stable foot baseline and pivot; vertical drift is allowed only when it represents intentional motion such as jumps or knockback
- verification reports distinguish raw-generated-source failures from final-normalized-sheet failures
- frame 01 matches the shipped sprite when lockback is enabled
- grid preview, checkerboard preview, and live in-engine screenshot all look correct before any in-engine asset index update

## References

- Detailed workflow: `../../references/sprite-pipeline.md`
- Shared frontend context: `../game-ui-frontend/SKILL.md`
