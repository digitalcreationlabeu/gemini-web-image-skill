# Gemini Web Image Skill

An agent skill for generating images for free through **Gemini web** (`gemini.google.com`) using a real logged-in browser session.

Useful when you want Gemini/Nano Banana image generation without a paid image API.

## What it does

- Opens Gemini web in a real browser (via browser automation)
- Sends an image prompt
- Waits for generation
- Downloads the generated image to disk
- Reports the real file path

## Requirements

- A logged-in Google account in your browser
- Browser automation / browse MCP connected to a real browser
- No passwords handled by the skill

## Files

- `SKILL.md` — skill instructions and workflow

## Notes

- Free web usage may have quota/limits depending on account/region.
- Gemini UI labels can change; the skill relies on snapshot-based browser automation.
- The delivered result should be the downloaded image file, not a screenshot.

## License

Add a license before publishing if needed.
