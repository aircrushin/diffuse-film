---
name: diffuse-film
description: Create or edit luminous white-paper editorial zine posters that combine sparse archival collage, Fujifilm-like analog color, one vivid ink anchor, and soft cyan-mint-peach diffuse light. Use for avant-garde minimal posters, event or social-photo concepts, poetic campaign art, film-inspired paper graphics, or requests to transform an existing image into a cleaner white-background zine aesthetic with optical gradients.
---

# Diffuse Film

Create a finished raster poster with the built-in `image_gen` tool. Support both new generation and targeted editing of an existing image.

## Visual identity

- Use a tall 3:5 or 4:5 canvas with a flat scanned-paper appearance.
- Keep 70%-88% of the frame as luminous soft-white or warm chalk-white negative space.
- Place one compact visual cluster occupying roughly 10%-25% of the canvas; keep it away from the edges.
- Build the cluster from one subject, archival photo fragments, torn paper, type, or a small conceptual relationship.
- Use one unmistakable high-chroma graphic anchor, preferably cobalt or ultramarine ink, occupying about 1%-3% of the canvas.
- Give photographs an analog film response: cyan-green shadows, creamy warm highlights, restrained reds, lifted blacks, fine 35mm grain, and soft highlight rolloff.
- Add one broad diffuse-light family: cyan or mint haze blending into blush-peach or soft coral exposure leak, with optional pale lilac only where the fields overlap.
- Make gradients behave like projected light, lens fog, paper reflection, or film exposure. Use irregular feathering; never render a pasted rectangle or obvious radial circle.
- Use sparse typewriter, monospaced, serif, or restrained grotesk type. Prefer one short phrase plus optional archive microtext.
- Preserve a tactile mix of fine paper fibers, risograph grain, xerox softness, halftone, ink bleed, or slight misregistration without making the paper dirty.

Avoid yellow parchment, brown grime, dense scrapbooking, glossy mockups, commercial product-ad hierarchy, stock-photo smiles, UI chrome, hard shadows, 3D blobs, neon, cyberpunk, rainbow gradients, and decorative clutter.

## Workflow

1. Extract the subject, emotional tone, exact required text, and output format. Infer tasteful defaults when absent.
2. Select one composition:
   - `small-orbit`: fragments exchange around a shared center; best for real-time, interaction, or community.
   - `offset-window`: one photo or texture window with drifting type; best for memory or place.
   - `type-fragment`: rough type is the focal object with a secondary image trace; best for statements.
   - `single-specimen`: one isolated object with nearly empty paper; best for poetic themes.
3. For an existing local image, inspect it first with `view_image`, then edit it with `image_gen` using `referenced_image_paths`. State exactly what must remain unchanged.
4. For a new image, call `image_gen` without image references.
5. Inspect the result. Make at most one correction when the background is not sufficiently white, the color anchor disappears, text changes, or the gradient looks digital.
6. Return the rendered image, saved path, exact final prompt, mode (`create` or `edit`), and selected composition.

## Prompt compiler

Write the final prompt as four compact paragraphs in this order.

### 1. Canvas and geometry

Specify aspect ratio, bright matte paper, negative-space percentage, cluster size, and placement.

### 2. Subject and preserved content

Translate the theme into one imageable metaphor. For edits, enumerate the composition, objects, colors, and exact text that must remain unchanged. Never casually redesign an input image.

### 3. Film, color, and typography

Specify the analog color response, exact high-chroma hue and area, short verbatim text, print defects, and the cyan-mint-to-peach diffuse exposure light. Keep the color family controlled.

### 4. Finish and hard avoids

Specify flat scanned paper, quiet editorial mood, and the avoid-list. Require no extra text, logo, watermark, frame, or mockup.

## Editing defaults

When asked to apply this aesthetic to an image:

- Preserve the source's core composition and semantic focal point.
- Preserve all requested text verbatim, once, in its original placement unless the user requests a layout change.
- Replace beige or yellow paper with soft white; reduce stains and dark specks while retaining fine fibers and grain.
- Keep existing strong brand colors unless asked to recolor them.
- Apply film character mainly to photographic material, not to typography or flat graphic shapes.
- Let diffuse light cross both paper and subject subtly so it feels optically integrated.

## Quality gate

Confirm before returning:

- The poster reads as mostly bright paper at thumbnail size.
- One compact focal cluster and one dominant color anchor are obvious.
- Photographs feel analog without a heavy preset or crushed blacks.
- The gradient is broad, feathered, asymmetric, and physically integrated.
- Text is exact, appears once, and remains legible.
- No unintended logo, UI, extra copy, watermark, frame, or mockup appears.

If one check fails clearly, regenerate once with a targeted correction. Do not keep iterating after one correction.
