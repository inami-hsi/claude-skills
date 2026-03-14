---
name: manga-generator
description: Generate a 4-panel manga (4コマ漫画) with dynamic, irregular panel layouts from a keyword or theme. Use this skill when users want to create manga, comic strips, 4-koma, yonkoma, or any kind of sequential art panels. Also trigger when users mention keywords like "漫画", "4コマ", "コマ割り", or want to turn an idea/keyword into a visual comic story. Even if the user just gives a single word or short phrase and asks for manga or a comic, use this skill.
---

# Manga Generator

Transform a keyword or theme into a 4-panel manga (4コマ漫画) with dynamic, irregular panel layouts. The output is a single self-contained HTML file that renders the manga with hand-drawn style illustrations using HTML5 Canvas.

## Overview

This skill takes a keyword and produces:
1. A short manga story concept derived from the keyword
2. A 4-panel manga with **irregular, dynamic panel layouts** (変則コマ割り) — not a boring grid
3. Manga-style visual elements: speed lines, screentones, speech bubbles, and expressive characters

The key differentiator is the **irregular panel layout** (変則コマ割り). Traditional 4-koma uses uniform vertical panels. This skill intentionally breaks that convention with:
- Panels of varying sizes that reflect dramatic weight
- Diagonal splits and angular borders
- Overlapping panels for emphasis
- Panels that break the gutter (コマからはみ出す演出)

## Process

### Step 1: Story Creation from Keyword

Take the user's keyword and craft a minimal 4-beat story following the classic 起承転結 (kishōtenketsu) structure:

- **起 (Ki - Introduction)**: Set up the situation. Introduce the character and context related to the keyword.
- **承 (Shō - Development)**: Develop the situation. Something happens that builds on the introduction.
- **転 (Ten - Twist)**: The unexpected turn. A surprising development that recontextualizes everything.
- **結 (Ketsu - Conclusion)**: The punchline or resolution. Often humorous or emotionally resonant.

Write a brief description for each panel: what's happening, the character's expression/pose, any dialogue or sound effects, and the emotional weight (which determines panel size).

### Step 2: Panel Layout Design

Design an irregular layout that serves the story. The emotional weight of each panel dictates its size and placement.

**Layout Principles:**
- The **転 (twist)** panel should typically be the largest — it's the dramatic climax
- The **起 (intro)** panel can be smaller — it's just setting the scene
- Use diagonal or angled panel borders to create dynamism
- Allow at least one panel to "break out" of its borders for emphasis
- Maintain reading order: right-to-left, top-to-bottom (Japanese manga convention), but left-to-right is also acceptable for international audiences — choose based on context

**Layout Patterns to Consider** (pick one or create a hybrid):

Pattern A — "Diagonal Impact":
```
┌──────────┬────────┐
│          │   2    │
│    1     ├───/────┤
│          │ /  3   │
├─────/────┤        │
│   /      ├────────┤
│  4 (big) │        │
│          │        │
└──────────┴────────┘
```

Pattern B — "Explosion":
```
┌────┬───────────┐
│ 1  │           │
│    │     2     │
├────┘    ┌──────┤
│         │      │
│    3    │  4   │
│ (large) │      │
└─────────┴──────┘
```

Pattern C — "Cascading":
```
┌──────────────────┐
│        1         │
├─────┬────────────┤
│     │            │
│  2  │     3      │
│     │            │
├─────┴──┬─────────┤
│        │    4    │
└────────┴─────────┘
```

Pattern D — "Dynamic Angles":
```
┌───────────┬──────┐
│           │  2   │
│     1    /│      │
│        /  ├──────┤
│      /    │      │
├─────┤     │  3   │
│     │     │      │
│  4  ├─────┴──────┤
│     │            │
└─────┴────────────┘
```

These are starting points. Feel free to create entirely new layouts. The key is that every layout should feel intentional — the panel shapes serve the storytelling, not decoration.

### Step 3: Visual Rendering

Create a self-contained HTML file that renders the manga using HTML5 Canvas.

**CRITICAL: Read the template first.**
Before writing any code, read `templates/viewer.html` to understand the base structure. Use it as the starting point.

**Visual Style Requirements:**

1. **Panel Borders**: Bold black borders (2-4px). Irregular panels use clip paths for non-rectangular shapes.

2. **Characters**: Draw characters using canvas primitives in a manga/anime-inspired style:
   - Expressive faces with large eyes (manga-style)
   - Simple but recognizable body poses
   - Hair and clothing details that convey character
   - Exaggerated expressions for comedic effect (デフォルメ)

3. **Speech Bubbles (吹き出し)**:
   - Round bubbles for normal speech
   - Spiky/jagged bubbles for shouting
   - Cloud-shaped for thinking
   - Tail points toward the speaker
   - Text in appropriate size, readable

4. **Manga Effects (効果)**:
   - **Speed lines (集中線)**: Radiating lines for focus/impact
   - **Screentones (スクリーントーン)**: Dot patterns for shading using canvas patterns
   - **Motion lines**: Show movement direction
   - **Impact marks**: Stars, sweat drops, shock lines
   - **Sound effects (擬音語)**: Rendered as stylized text — "ドーン!", "ガーン!", etc.

5. **Background**:
   - Simple but effective backgrounds per panel
   - Can range from detailed (buildings, nature) to abstract (speed lines, blank for comedic timing)
   - Use screentone patterns for atmosphere

6. **Typography**:
   - Use a clean sans-serif font for dialogue
   - Sound effects should be bold, large, and integrated into the art
   - Panel numbers or reading order indicators are optional

### Step 4: Output

Output a single self-contained HTML file. The file should:
- Work immediately in any browser with no dependencies
- Include all CSS and JavaScript inline
- Render at a reasonable size (around 800x1100px, portrait orientation like a manga page)
- Include a title derived from the keyword
- Optionally include a "Regenerate" button that creates variations

## Technical Notes

- Use `CanvasRenderingContext2D` for all drawing — no external libraries needed
- For screentone effects, create canvas patterns with small dots or lines
- Use `clip()` and `Path2D` for irregular panel shapes
- For speech bubbles, combine arcs and bezier curves
- Characters can be stylized/simplified — this is art, not photorealism
- Use seeded randomness if providing a regenerate feature, so variations are reproducible

## Example

**Input**: "coffee"

**Story (起承転結)**:
- 起: Office worker stares at empty coffee mug, looking tired
- 承: Goes to the break room, finds the coffee pot empty
- 転: Discovers a coworker has been hiding a secret premium coffee stash
- 結: Both sitting happily, sharing the fancy coffee, now best friends

**Layout**: Pattern B — the 転 panel (discovery scene) is the largest to emphasize the dramatic reveal.

## Important Reminders

- The irregular panel layout is the **core feature**. Never fall back to a simple 2x2 grid.
- Every manga should tell a complete mini-story with 起承転結 structure.
- The visual style should feel like manga, not like a western comic or a diagram.
- Characters should have expressive, exaggerated manga-style faces.
- Sound effects and visual effects are essential to the manga feel.
- The output must be a single, self-contained HTML file that works anywhere.
