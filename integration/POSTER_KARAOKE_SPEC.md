# Auralis × Mochy Poster Lyrics Integration

## Target behaviour

Auralis must combine its original player composition with Mochy's native Poster karaoke renderer:

- Keep the Auralis midnight background: near-black base with restrained violet/blue ambient gradients. Do not derive the background from album artwork.
- Show the complete timed-lyrics list in a vertically scrollable viewport.
- Render the active line with the same word/letter-level karaoke animation and timing behaviour used by Mochy's Poster player.
- Keep completed lines visible in a subdued state and upcoming lines visible at normal muted emphasis.
- Auto-follow the active line smoothly during playback without preventing manual scrolling through the full lyrics.
- Show the track title only; omit artist/singer metadata.
- Retain the compact previous/play-pause/next transport, separate queue action, and thin seekable progress bar.

## Integration boundary

The current Auralis repository contains a JSON module manifest and a standalone HTML visual prototype. Those files do not contain Mochy's Kotlin/Jetpack Compose player implementation. The manifest's experimental lyric properties are not a substitute for the native Poster renderer and must not be treated as proof that Poster karaoke animation is enabled.

The actual implementation belongs in a Mochy app source tree. It must use the same timed lyric data and playback position that the native Poster player uses, while placing the renderer inside a full-list scrolling container. The active-line transition and word-progress animation must remain driven by the playback clock, not by an independent timer.

## Required source-level work in a Mochy fork

1. Inspect the current Poster renderer in `ui/player/styles/ExpressiveText.kt` and its call site in `ui/player/styles/AlternatePlayerStyles.kt`.
2. Inspect the full-list renderer in `ui/player/styles/SkinFlowLyrics.kt` and the module manifest parser in `modules/skin/SkinPlayerParser.kt`.
3. Trace the lyric entry model and playback-position flow before changing composables.
4. Extract or reuse the Poster karaoke line renderer in the full-list layout; do not approximate its animation with static line highlighting.
5. Add smooth active-line auto-follow while preserving user access to earlier and later lines.
6. Bind the existing Auralis controls and progress UI to Mochy's native player state/actions.
7. Build and test in the Mochy Android project with timed lyrics, missing lyrics, seeking, track changes, and manual lyric scrolling.

## Current status

This repository does not include the Mochy Kotlin app source, so the native renderer cannot be implemented or verified here. This document records the integration contract; it does not claim that the Kotlin integration is complete. The implementation requires a writable fork of `realidkroo/Mochy-Music`.
