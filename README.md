# NOVA Research Agent — AI video topic research and script assistant

NOVA collects a small set of public AI-video-tool discussion signals and prepares a short-form video production plan.

## What it does

- Queries the Hacker News Algolia search API for recent AI video tool stories.
- Reads GitHub's public Python trending page for a small number of trending repositories.
- Saves source titles and URLs to `reports/research_latest.json`.
- Writes a video script and scene prompt plan to `scripts/latest_video_script.md`.
- Attempts to create a French voiceover MP3 with Edge TTS in `audio/latest_voiceover.mp3`.

## What it does not do

- It does not generate or edit the final video.
- It does not publish to TikTok, YouTube, or Instagram.
- It does not verify that any third-party AI video tool still has free credits or permits commercial use.
- It does not guarantee views, followers, monetization, or revenue.
- Public trend signals are limited and may not represent audience demand.

## Run

```bash
python -m pip install -r requirements.txt
python agent.py
```

No Gemini API key is used by the current implementation. The workflow runs daily at 08:00 UTC and can also be started manually. It may fail to create audio if the external TTS service is unavailable; the research and script are still saved.

## Zero-budget workflow

1. Review every source URL and confirm the tool's current free allowance and commercial-use terms.
2. Adapt the script to your own audience and verify the claims.
3. Create visuals only with tools whose free terms you have checked.
4. Assemble and publish manually in an editor.
5. Track retention, saves, comments, and profile visits; do not treat views alone as proof of sales.

## Monetization path

The most realistic first offer is a weekly **creator research and script pack** for a defined niche, delivered manually with source links, hooks, scene prompts, and a voiceover when available. Validate demand before selling subscriptions.

No checkout, publishing account integration, or verified sales are configured.
