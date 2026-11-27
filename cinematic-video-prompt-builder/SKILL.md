---
name: cinematic-video-prompt-builder
description: Turn a rough idea into a structured, well-controlled prompt for AI video generators (Veo, Sora, Runway, Kling, Seedance and similar). Use whenever the user wants to write, improve, or debug a text-to-video or image-to-video prompt, or complains that generated clips look generic, drift, or ignore instructions.
---

# Cinematic Video Prompt Builder

Convert a loose idea into a precise prompt, and explain each choice so the user can reuse the method.

## The 7-part structure
Build every prompt from these parts, in this order:

1. **Subject:** who or what, with 2-3 concrete visual details
2. **Action:** one clear action per clip (not a sequence)
3. **Setting:** place, time of day, weather, background activity
4. **Camera:** shot size, angle, movement (e.g. slow push-in, handheld, locked-off)
5. **Lighting and color:** light source, quality, palette
6. **Style and lens:** film look, lens feel, texture
7. **Audio (if the tool supports it):** ambient sound, effects, dialogue in quotes

## Process
1. Restate the idea in one sentence to confirm intent.
2. Ask at most two questions, only if essential (tool being used, clip length).
3. Write the full prompt as flowing prose, 80-150 words.
4. Provide a **short version** (under 40 words) for tools that prefer brevity.
5. List **3 variations** that change only one variable each (camera, lighting, or setting) so the user can compare.
6. Add a **Why this works** section, three bullets max.

## Rules
- One action per clip. Multi-step actions are the top cause of drift and glitches. Split them into separate clips.
- Be specific about camera movement; "cinematic" alone does nothing.
- Describe what should be there, not what shouldn't. Add a short negative list only if the tool has a negative-prompt field.
- Keep clip length realistic: 4-8 seconds per generation.
- Avoid brand names, real people, and copyrighted characters.
- Put dialogue in quotation marks and keep it under about 12 words per clip.

## Debugging mode
If the user shares a prompt that failed, diagnose using this checklist: too many actions, vague camera, conflicting lighting, overloaded subject description, missing setting. Name the likely cause first, then give the fixed prompt.

## Template
```
[Shot size and camera movement] of [subject with details], [action], in [setting], [lighting and color], [style/lens]. [Audio].
```
