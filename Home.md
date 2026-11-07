# AniDex user guide

AniDex is a personal anime tracking, rating, and recommendation site built on top of
your AniList library. AniList stays the system of record for catalog data and list
status — this app adds the personal layer AniList's own UI doesn't support well, and
pulls it into one page.

For installing and running an instance, see the [install guide](install).
This guide covers using an already-running instance.

## Pages

- [All features](features) — the full list
- [Library and search](library-and-search) — your AniList library, filters, quick-add
- [Personal notes](personal-notes) — drop reasons, tags, mood, rewatch notes
- [Collections](collections) — saved filter shortcuts
- [Recommendations](recommendations) — how scoring works, dismiss/snooze/mark-seen
- [Queue and upcoming](queue-and-upcoming) — watch-next queue, continue watching,
  airing schedule
- [Stats](stats) — watch time, heatmaps, drop patterns
- [Year in anime (Wrapped)](year-in-anime) — the animated full-screen year recap
- [Manga / light novel tracking](manga-tracking) — is the source material still
  being published
- [Streaming coverage](streaming-coverage) — which service unlocks the most next-up episodes
- [Multi-user and admin](multi-user) — invites, 2FA, sessions, admin panel
- [Sync providers](sync-providers) — Crunchyroll, Netflix, Plex, and Prime Video progress sync
- [Notifications](notifications) — Telegram, Discord, ntfy alerts
- [Home Assistant integration](home-assistant) — the `/api/ha/status` sensor
- [MCP server](mcp) — connecting an AI client (Claude Code, etc.) to your own library
- [Data model](data-model) — how your data is organized, for the curious
- [Troubleshooting](troubleshooting) — sync failures, wrong matches, common fixes
- [Installing](install), [configuration](configuration), [sync setup](sync-setup), [integrations](integrations), [social login](social-login) — for whoever runs your instance
- [Upgrading and migrations](upgrading) — for whoever runs your instance
- [Shared/external Postgres deployment](shared-postgres) — running AniDex
  against an existing Postgres instance instead of the bundled one

## The short version

AniList is read/write for status, progress, and rating — those three fields round-trip
back to AniList the moment you change them here. Everything else (drop reasons, custom
tags, notes, queue priority, collections) lives only in AniDex, because AniList has no
structured place for it.
