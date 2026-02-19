---
name: masonry-ad-production
description: >
  AI video ad production pipeline using Masonry CLI. Use this skill when the user wants to
  create AI-generated product advertisement videos, generate consistent character and product
  frames across multiple scenes using reference chaining, plan multi-scene image generation
  workflows, or produce first-frame images for image-to-video animation. Triggers on requests
  involving ad production, product video creation, scene generation, or multi-frame consistency
  with Masonry CLI.
---

# Masonry Ad Production — AI Video Ad Pipeline

A comprehensive skill for producing AI-generated product advertisement videos using Masonry CLI. Covers the full pipeline from brief analysis to first-frame generation to video clip creation.

## When to use this skill

Use when the user wants to:
- Create AI-generated product advertisement videos
- Generate consistent character/product frames across multiple scenes
- Plan and execute a multi-scene image generation workflow with reference chaining
- Produce first-frame images for image-to-video animation
- Work with Masonry CLI for ad production

---

## 1. BRIEF ANALYSIS WORKFLOW

When given a video brief/script, always extract and organize:

1. **Product details**: Brand name, product type, packaging design, key claims, ingredients
2. **Scene breakdown**: Number of scenes, timestamps, story beats
3. **Character description**: Age, ethnicity, build, complexion, wardrobe per scene
4. **Visual arc**: Color palette progression, lighting changes, mood shifts
5. **Technical specs**: Aspect ratio, duration, target platform
6. **Reference assets**: Product photos, reference videos, brand guidelines

Always read ALL files in the project folder before starting — PDFs, images, markdown docs. Product photos are critical reference assets.

---

## 2. MODEL SELECTION GUIDE

### Image Models

| Model | Key | Max Refs | Best For | Resolutions (16:9) |
|-------|-----|----------|----------|-------------------|
| **Nano Banana** | `gemini-2.5-flash-image` | 3 | Fast staging/testing | 1344x768 (1k) |
| **Nano Banana Pro** | `gemini-3-pro-image-preview` | 14 | Production quality | 1376x768 (1k), 2752x1536 (2k), 5504x3072 (4k) |
| **SeedDream 4.5** | `seedream-4-5` | 14 | Alternative high quality | 2560x1440 |
| **FLUX Kontext Max** | `flux-kontext-max` | 0 | Style transfer only | 1024x576 |
| **GPT 4o Image** | `gpt-4o-image` | 0 | Style transfer, inpaint | Various |

**Recommended workflow:**
- Start with **Nano Banana** for fast iteration and prompt testing
- Switch to **Nano Banana Pro at 2K** (`--aspect 16:9@2k`) for production frames
- Use **4K** only for final hero/pack shots if needed

### Video Models

| Model | Key | Capabilities | Best For |
|-------|-----|-------------|----------|
| **Veo 3.1 Fast** | `veo-3.1-fast-generate-preview` | text-to-video, image-to-video | Fast staging, testing motion |
| **Veo 3.1** | `veo-3.1-generate-preview` | text-to-video, image-to-video | Higher quality staging |
| **Kling 2.6 Pro** | `kling-v2-6-pro-i2v` | image-to-video only | Production (requires first frame) |
| **Kling 3.0 Pro** | `kling-v3-pro` | text-to-video, image-to-video | Production (supports first + last frame) |

**Key video flags:**
- `--image` / `-i`: First frame image (critical for consistency)
- `--last-image`: Last frame (Kling 3.0 only — useful for scene transitions)
- `--duration`: 4, 6, or 8 seconds
- `--no-audio`: Disable audio generation
- `--person-generation allow_adult`: Required for Veo models with people

---

## 3. REFERENCE CHAIN STRATEGY (Critical for Consistency)

The #1 problem in AI-generated ads is **character and product inconsistency** across scenes. The solution is a **reference chain** — generating anchor images first, then feeding them as `--ref` inputs to subsequent generations.

### The Pattern

```
ROUND 1 — Anchor Generation (parallel, no cross-dependencies)
  ├── Character Anchor Scene (establishes face/build/skin tone)
  │     No --ref needed. Pure text-to-image.
  │     OUTPUT → REF-CHAR
  │
  └── Product Anchor Scene (establishes product in cinematic context)
        --ref [real product photo]
        OUTPUT → REF-PRODUCT-HERO

ROUND 2 — Character Scenes (parallel, depend on Round 1)
  ├── Each scene uses: --ref REF-CHAR
  ├── Scenes with product also add: --ref [real product photo]
  └── Environment scenes can chain: --ref [previous environment output]

ROUND 3 — Product-Only Scenes (parallel with Round 2)
  ├── Each scene uses: --ref REF-PRODUCT-HERO --ref [real product photo]
  └── Pack shots use: --ref [all real product photos]
```

### Rules
1. **Always generate character anchor FIRST** — this is the face-lock for all subsequent human scenes
2. **Always use real product photos as refs** for product scenes — never rely on text description alone
3. **For bedroom/environment continuity**, use the first bedroom scene output as ref for later bedroom scenes
4. **Nano Banana max 3 refs** — choose the most important ones
5. **Nano Banana Pro max 14 refs** — you can be more generous
6. **Round 2 and Round 3 can run in parallel** since they don't depend on each other

---

## 4. PROMPT ENGINEERING FOR AD FRAMES

### Structure (in order of importance)
```
1. Style/format declaration
2. Shot type + camera angle
3. Subject description + action (or "same man from reference image")
4. Environment/setting
5. Lighting description
6. Color grading direction
7. Composition (16:9, rule of thirds, text overlay space)
```

### Key Principles

**Ref-aware prompting:**
- When using `--ref` for character: Say "The same man from the reference image" — do NOT re-describe the full character (age, complexion, build, etc.). The model will fight between text and ref if both are detailed.
- When using `--ref` for product: Say "The product bottle from the reference image, matching its exact design" — then list only the key label elements as reinforcement.

**Concise over verbose:**
- Gemini models (Nano Banana / Pro) work better with focused, clear prompts
- Avoid essay-length descriptions — break into logical paragraphs
- Put the most critical visual instruction first

**Negative prompts matter:**
- Always include `--negative-prompt` to steer away from failure modes
- Common negatives for ad frames: `cartoon, illustration, anime, low quality, blurry`
- Scene-specific negatives: `cool tones` for warm scenes, `warm tones` for cool scenes
- Posture negatives: `sitting up, standing` for sleeping scenes, `tired expression` for energetic scenes

**Posture/position specificity:**
- For sleeping scenes: Specify "lying flat on his back", "head resting squarely on pillow", "arms resting naturally by sides", and use overhead/top-down camera angle
- For stretching scenes: Specify "stretching arms upward"
- For massage scenes: Specify "hands on his head, fingers massaging scalp"
- Add posture negatives to prevent wrong positions

**Color grading as storytelling:**
- Warm amber/orange = heat, discomfort, problem
- Cool blue/teal = cooling, product, relief
- Warm-cool balanced = transition, application
- Cool blue-silver = night, sleep, calm
- Warm golden (clean) = morning, energy, resolution
- Cool blue premium = brand, pack shot, trust

**Icy vs Water:**
- For cooling products, "icy" and "frost" read better than "water splash"
- Use: frost crystals, ice particles, frozen mist, cold vapor, frost condensation
- Avoid: water splash, liquid, aquatic, wet (reads as water product, not cooling)

---

## 5. COMMAND PATTERNS

### Image Generation
```bash
# Anchor — no refs
masonry image "<prompt>" \
  --model gemini-3-pro-image-preview \
  --aspect 16:9@2k \
  --negative-prompt "<negatives>" \
  -o ./scene1.png

# With refs
masonry image "<prompt>" \
  --model gemini-3-pro-image-preview \
  --aspect 16:9@2k \
  --ref ./character_anchor.png \
  --ref ./product_photo.jpg \
  --negative-prompt "<negatives>" \
  -o ./scene5.png
```

### Job Management
```bash
# Check status
masonry job status <job-id>

# Download when complete
masonry job download <job-id> -o ./output.png

# IMPORTANT: download fails if job is still pending
# Always check status or wait before downloading
```

### Video Generation (Phase 2)
```bash
# Image-to-video with first frame
masonry video "<motion prompt>" \
  --model kling-v3-pro \
  --image ./scene1.png \
  --aspect 16:9 \
  --duration 4 \
  --negative-prompt "blur, distort, low quality" \
  -o ./scene1_video.mp4

# Veo with person generation enabled
masonry video "<motion prompt>" \
  --model veo-3.1-fast-generate-preview \
  --image ./scene1.png \
  --aspect 16:9 \
  --duration 4 \
  --person-generation allow_adult \
  -o ./scene1_video.mp4
```

---

## 6. TIMING AND JOB MANAGEMENT

- **Nano Banana**: ~10-15 seconds per image
- **Nano Banana Pro at 2K**: ~30-90 seconds per image (can take longer)
- **Video generation**: 1-5 minutes per clip

**Best practice:** Wait at least 15s before first status check. If still pending, wait 20s more. Don't hammer the status endpoint.

**Parallel execution:** Launch all independent jobs in parallel (multiple Bash tool calls in one message). Only wait sequentially when there's a dependency (e.g., need Scene 2 output as ref for Scene 6A).

---

## 7. QUALITY CONTROL CHECKLIST

Before approving a frame set for video generation:

### Character Consistency
- [ ] Same face shape, skin tone, and build across ALL character scenes
- [ ] Hair progression matches script (messy → oiled → groomed)
- [ ] Wardrobe matches script per scene
- [ ] Expressions match the story beat (exhausted → pain → relief → peaceful → energetic)

### Product Consistency
- [ ] Bottle design matches real product photos
- [ ] Label text is legible (Hindi text, brand name)
- [ ] Same bottle in all product scenes
- [ ] Product colors (maroon/red) pop against backgrounds

### Visual Arc
- [ ] Color grading follows the planned arc (warm → cool → balanced → etc.)
- [ ] Lighting matches scene mood
- [ ] No color bleed between phases (no blue in warm scenes, no amber in cool scenes)

### Composition
- [ ] All frames are 16:9
- [ ] Space allocated for text overlays where needed
- [ ] Subject positioning follows the brief (rule of thirds, center, etc.)

### Posture & Action
- [ ] Sleeping scenes: person lying flat, centered on bed, natural posture, overhead angle
- [ ] Massage scenes: hands on head, fingers in hair, peaceful expression
- [ ] Morning scenes: stretching, upright, confident posture
- [ ] Product scenes: bottle centered, well-lit, label facing camera

---

## 8. COMMON PITFALLS & FIXES

| Problem | Cause | Fix |
|---------|-------|-----|
| Different faces across scenes | No ref chain | Generate character anchor first, use as --ref for all human scenes |
| Product bottle looks wrong | Text description only | Use real product photo as --ref |
| Water instead of ice/frost | Prompt says "splash" | Use "frost crystals, ice particles, frozen mist, cold vapor" instead |
| Wrong sleeping posture | Side-angle camera, vague posture description | Use top-down/overhead angle, specify "lying flat on back, centered on bed, head on pillow" |
| Same image on regeneration | Identical prompt | Change seed, adjust prompt wording, or modify angle/composition |
| Job download fails | Job still pending | Check status first, wait 20-30s between retries |
| Scene 6A ref error | Scene 2 not downloaded yet | Ensure dependency outputs exist before launching dependent jobs |
| Overly verbose prompts ignored | Gemini loses focus | Shorten prompt, put key instruction first, use paragraphs not walls of text |
| Ref image not found | Wrong path | Use absolute paths for all --ref and -o flags |

---

## 9. TYPICAL AD NARRATIVE ARC

Most Indian FMCG product ads follow this structure:

```
Problem (Scenes 1-2)    → Show the pain point
  ↓
Product Entry (Scene 3)  → Hero reveal with dramatic effect
  ↓
Credibility (Scene 4)    → Ingredients/science/Ayurvedic heritage
  ↓
Usage (Scene 5)          → Product in action (champi/application)
  ↓
Benefits (Scenes 6A-6B)  → Transformation/results
  ↓
Pack Shot (Scene 7)      → Brand recall, tagline, CTA
```

Color arc follows the emotional arc: Warm/oppressive → Cool/dramatic → Natural/fresh → Balanced → Peaceful → Energetic → Premium cool.
