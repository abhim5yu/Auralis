# Auralis

A lyrics-first music player interface for Mochy.

## Source

- `prototype/index.html` — the original Auralis HTML prototype, preserved as the visual reference.
- The prototype includes the midnight palette, ambient gradients, synchronized lyric focus/blur states, track metadata, transport controls, queue popover, and progress scrubber.

## Integration status

The HTML prototype is the design source of truth. It currently uses demo tracks and a Web Audio ambience, not Mochy's native playback session. A Mochy module must bind these UI elements to Mochy's supported player state/actions before it can replace the native player reliably.

Do not treat the standalone prototype as a finished Mochy module yet.
