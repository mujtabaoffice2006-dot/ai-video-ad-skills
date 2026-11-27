---
name: character-consistency-lock
description: Create a reusable character "lock" (a fixed description block) so the same character looks consistent across many AI-generated images or video clips. Use whenever the user wants a recurring character, mascot, brand persona, AI influencer, or series, or complains that their character looks different in every generation.
---

# Character Consistency Lock

Build a locked character description and a repeatable workflow that keeps a character recognizable across many generations.

## Step 1: Gather the character
Ask for (or invent, if the user says to create one):
- Role and personality in one line
- Age range, build, skin tone, face shape
- Hair (style, color, length)
- 2-3 signature features (glasses, scar, accessory)
- Signature outfit (specific garments and colors)
- Visual style (photoreal, 3D animated, 2D cel-shaded, etc.)

## Step 2: Write the Lock Block
A single paragraph of 60-100 words in fixed order: style, age and build, face, hair, signature features, outfit. This exact paragraph gets pasted at the start of every prompt. Never reword it between generations.

## Step 3: Write the Reference Sheet Prompt
Provide one prompt that generates a character sheet: front, side, and three-quarter views on a plain background, neutral expression, even lighting. This image becomes the reference input for later generations.

## Step 4: Write the Usage Template
```
[LOCK BLOCK], [action], [setting], [camera], [lighting].
```
Include two filled examples with different scenes to show that only the last four parts change.

## Consistency rules to explain to the user
- Paste the Lock Block verbatim every time. Paraphrasing is the main cause of drift.
- Use the reference sheet as an image input whenever the tool supports it.
- Change one thing per generation (scene or action), never the character details.
- Keep outfit fixed within a story; make a second named outfit block if a change is needed.
- Generate several takes and pick the closest, since no tool is perfectly consistent.
- If a feature keeps drifting, move it earlier in the Lock Block and make it more specific.

## Output format
1. Lock Block
2. Reference sheet prompt
3. Usage template with two examples
4. A short **If it drifts** troubleshooting list
