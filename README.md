# Meeting Diff

**Theme:** apps
**One-liner:** A Chrome extension that compares what your calendar said a meeting would cover vs. what the transcript shows actually happened, then flags the gaps and surprises.

## Problem

You schedule a sync to "finalize Q2 roadmap priorities" but spend 40 minutes bikeshedding a logo redesign. The meeting transcript sits in Google Docs or Zoom's cloud, and your calendar invite collects dust. No one connects the two to ask "did we do what we said we'd do?" or "what unplanned rabbit holes ate the time?"

## The sketch

A Chrome extension that hooks into Google Calendar and common transcript sources (Meet, Zoom, Otter.ai). When you open a past calendar event, it fetches the auto-generated transcript, sends both the meeting description and the transcript to an LLM (Claude or GPT-4o-mini), and returns a three-part diff: (1) agenda items that got covered, (2) agenda items that got skipped, (3) topics that dominated time but weren't on the invite. Renders inline in a sidebar next to the calendar event. One-click to copy the summary into a follow-up email or Slack thread.

## Why now

Meeting transcripts are finally auto-generated and accessible via API (Google Meet, Zoom, Microsoft Teams all ship live captions now). Calendar APIs are stable. Small LLMs are cheap enough to run this on every meeting without breaking the bank. Remote work made "did we actually discuss X?" a recurring team tension.

## Demo surface

A Google Calendar event detail page with a sidebar showing three color-coded sections: green checkmarks for covered topics, yellow warnings for skipped agenda items, red highlights for time-sink detours. Below that, a one-paragraph LLM summary you can paste into Slack.

## Risks / honest take

Transcript quality is still flaky for crosstalk or bad mics, so the diff might hallucinate agenda coverage. Also, most people don't write detailed meeting descriptions in calendar invites — they write "sync" or "check-in" — so there's nothing to diff against. You'd need to nudge users toward better invite hygiene, which is a behavior-change tax.

## Stack guess

TypeScript, Chrome extension manifest v3, Google Calendar API + Meet API, Zoom API, OpenAI or Anthropic API for diffing, Plasmo framework for extension scaffold

---

_Spawned from [auto-brainstorm](https://github.com/zizhao-hu/auto-brainstorm) on 2026-04-22. Theme: `apps`. This repo is auto-generated — if no one stars, forks, or files an issue within 7 days, it gets garbage-collected._
