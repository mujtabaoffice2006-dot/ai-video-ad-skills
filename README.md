# AI Video Ad Skills

A small collection of reusable [Claude skills](https://claude.com/skills) for people making short-form video ads and AI-generated video content.

Each skill is a folder with a `SKILL.md` file that tells Claude how to handle one kind of task consistently.

## Skills

| Skill | What it does |
|---|---|
| [`ad-hook-generator`](./ad-hook-generator) | Generates and ranks scroll-stopping opening hooks for short-form ads |
| [`ugc-ad-script-builder`](./ugc-ad-script-builder) | Writes beat-by-beat UGC-style ad scripts with spoken lines and shots |
| [`cinematic-video-prompt-builder`](./cinematic-video-prompt-builder) | Turns rough ideas into structured prompts for AI video generators |
| [`character-consistency-lock`](./character-consistency-lock) | Builds a reusable character description so characters stay consistent |

## How to use
1. Download or clone this repo.
2. Add the skill folders you want to Claude (see Claude's skills documentation for the current upload steps).
3. Ask Claude for the task in plain language, for example: "Give me hooks for a reusable water bottle ad."

## Contributing
Issues and pull requests are welcome, especially new skills, improved instructions, and examples of the skills in use. Please keep contributions free of client work, personal data, or copyrighted material.

## License
MIT
