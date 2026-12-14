---
name: gemini-web-image
description: Generate images for free using Gemini web (gemini.google.com) through the user's logged-in browser via browse/browser automation. Use when the user wants free image generation with Gemini/Nano Banana on the web, when the internal image API is unavailable/has invalid credentials, or when asked to "genereaza imagine cu Gemini web", "use Gemini web for images", "Nano Banana free".
compatibility: Requires browse MCP connected to a real logged-in Chrome/Opera browser (preferred) or OpenCode in-app browser with a Google session. Uses tools.browse.* (Code Mode) or tools.browser.*.
---

# Gemini Web Image Generation (Free)

Generate images using Gemini's web UI (free tier, logged-in Google account) by automating the real browser. This avoids paid image API credentials.

## When to use
- User asks to generate an image with Gemini web / Nano Banana for free.
- Internal `generate_image` tool fails (e.g. invalid credentials) but the user has a Google account.
- Quick manual-style image generation is acceptable and browser automation is available.

## Prerequisites
- Preferred: `browse` MCP connected to the real browser with the user already logged into Google.
  - Check: `await tools.browse.status()` → `connected: true`.
  - If offline, wait a few seconds and retry; if not paired, tell the user to connect the browse extension.
- Fallback: OpenCode in-app browser (`tools.browser.*`) but user must be signed into Google there (manual sign-in; never handle passwords).
- Gemini URL: `https://gemini.google.com/app`

## Workflow (browse / real browser) — recommended

Goal: produce a real downloaded image file on disk (not a screenshot). Run step-by-step; use shell sleeps between checks because Code Mode has no timers.

```js
// 1) Open Gemini
const nav = await tools.browse.navigate({url:"https://gemini.google.com/app", name:"gemini-image"});
const tab = nav.tab; // keep this tab id

// 2) Snapshot to confirm logged-in prompt box
let snap = await tools.browse.snapshot({tab, limit:80});
return snap; // verify: textbox "Introdu o solicitare pentru Gemini"/"Enter a prompt..." exists and NO "Sign in" button
```

If not logged in, stop and ask the user to log in in their real browser.

```js
// 3) Fill prompt (ask explicitly for an image)
const prompt = "Generează o imagine: <descriere clară>. Include textul \"...\" (dacă e cazul). Stil: ...";
await tools.browse.fill({tab, ref:"<textbox-ref>", value: prompt});
await tools.browse.snapshot({tab, limit:60});
```

```js
// 4) Click Send ("Trimite mesajul" / "Send message")
await tools.browse.click({tab, ref:"<send-button-ref>"});
```

Wait/poll for generation (separate turns/steps):
- run `shell`: `ping -n 10 127.0.0.1 >nul` (Windows ~9s pause)
- then snapshot; repeat until you see "Descarcă imaginea la dimensiunea completă" / "Download full size image" button (and no "Oprește generarea..." / stop button).

```js
// 5) Confirm image ready
const snap = await tools.browse.snapshot({tab, limit:120});
return snap; // must contain download-image button ref
```

```js
// 6) DOWNLOAD the image (required) — saves to user's default Downloads folder
await tools.browse.click({tab, ref:"<download-image-button-ref>"});
```

Then locate the downloaded file (required proof) and report its full path:

```shell
python -c "import os,glob,datetime; d=os.path.expanduser('~/Downloads'); fs=sorted(glob.glob(d+'/*'), key=os.path.getmtime, reverse=True)[:5]; print('\n'.join([datetime.datetime.fromtimestamp(os.path.getmtime(f)).strftime('%Y-%m-%d %H:%M:%S')+' | '+str(os.path.getsize(f))+' | '+f for f in fs]))"
```

If the user asked for a specific output path, copy the downloaded file there (PowerShell `Copy-Item`) and report the destination path. Do not use a screenshot as the deliverable.

## Workflow (in-app browser) — fallback

Use `tools.browser.tabs.open({url:"https://gemini.google.com/app"})`, then `tools.browser.snapshot/click/type`.
- Same flow, but refs/IDs differ (`tabID` UUID, `@e...` refs).
- If not logged in, stop and ask the user to sign in manually.

## Prompt tips
- Be explicit: "Generează o imagine..." / "Create an image...".
- Specify subject, style, composition, colors, and exact text to render.
- For Romanian greeting cards, include the exact Romanian text in quotes.
- If Gemini returns text only, resend asking explicitly for image generation.

## Evidence / verification (required)
- Snapshot shows the download/copy image buttons = image generated.
- The downloaded image file exists on disk (Downloads or user-specified destination) with recent timestamp and non-zero size. Report the full path.
- Screenshot is optional only for debugging; never use screenshot as the delivered image.

## Limitations / safety
- Free web tier has quotas/limits (varies by account/region/age).
- Requires a logged-in Google account; never type or request passwords.
- Gemini UI labels/refs change (Romanian/English, A/B tests) — always snapshot and locate buttons by meaning.
- Generated images may contain text errors; verify important text.
- Close the tab when done if you opened it (`tools.browse.tabs({action:"close", tab})`).
