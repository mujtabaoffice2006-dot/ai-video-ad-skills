---
name: ad-hook-generator
description: Generate and rank scroll-stopping opening hooks (first 1-3 seconds) for short-form video ads on TikTok, Reels, and Shorts. Use whenever the user asks for hooks, openers, "first line", attention grabbers, or says their ad or video isn't getting watched past the first seconds, even if they don't say the word "hook".
---

# Ad Hook Generator

Produce a ranked set of opening hooks for a short-form video ad, with the reasoning behind each so the user learns what works.

## Inputs to collect (ask only for what's missing)
1. Product or offer, in one sentence
2. Target viewer (who they are, what they're struggling with)
3. Platform and length (e.g. 15s Reel)
4. Tone (funny, serious, premium, raw/authentic)

If the user gives a product and nothing else, make reasonable assumptions, state them in one line, and proceed.

## Hook types to cover
Generate at least one hook from each type so the user sees range:

| Type | Pattern | Example shape |
|---|---|---|
| Pain callout | Name the problem the viewer has right now | "Still doing X the hard way?" |
| Curiosity gap | Promise an answer, withhold it | "The reason your X keeps failing isn't what you think" |
| Pattern interrupt | Unexpected visual or sound in frame one | A weird action before any explanation |
| Social proof | Result or reaction up front | "I showed this to 10 people and..." |
| Bold claim | Specific, checkable, slightly controversial | "You don't need X to get Y" |
| Story open | Drop into the middle of a moment | "So I was halfway through X when..." |

## Output format
Give 8 hooks. For each:
- **Hook line** (spoken or on-screen text, under 12 words)
- **Opening visual** (what the viewer sees in the first second)
- **Type** (from the table)
- **Why it works** (one sentence)

Then score each 1-5 on three criteria and give a total:
- **Clarity**: understood in under 2 seconds with sound off
- **Curiosity**: makes the viewer need the next second
- **Relevance**: speaks to the specific viewer, not everyone

End with a **Top pick** and one sentence on why, plus the one hook to A/B test against it.

## Rules
- Hooks must be specific. "Amazing product!" scores 1 on everything.
- No false claims, fake statistics, or invented testimonials.
- Every hook needs a visual, not just words. Many viewers watch muted.
- If all hooks score under 12 total, say so plainly and suggest what input is missing.

## Common mistakes to flag
- Starting with a logo or brand intro
- Hook promises something the video never delivers
- Hook is a question with an obvious "no" answer
