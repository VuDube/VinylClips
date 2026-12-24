# BJAK — The Passion's Journey | 60s Viral Reel

Vertical video reel (9:16) promoting the BJAK 3LP gatefold vinyl release on deepArtSounds (dAS020LP).

## Video Specs

| Property | Value |
|----------|-------|
| File | `bjak_passions_journey_reel_60s.mp4` |
| Duration | 60.000s |
| Resolution | 1080x1920 (9:16 vertical) |
| Video codec | H.264, yuv420p, 30fps |
| Audio | AAC silent track (48kHz stereo) — replace with your audio |
| Size | ~4.7 MB |

## Structure

| Time | Segment | Visuals |
|------|---------|---------|
| 0–20s | The Passion's Journey | Front cover → gatefold → colored vinyl records |
| 20–40s | Groove Train | Vinyl close-ups → back cover tracklist |
| 40–60s | Windchimes | Gatefold forest reveal → flat-lay → CTA lockup |

## Overlays

- Gold (#D8B15A) + white text, Inter font family
- "BJAK / THE PASSION'S JOURNEY" title card
- "TRACK 2: GROOVE TRAIN" / "Hypnotic Peak-Time Underground House"
- "CONDITION: NEAR MINT (NM)" / "OUT NOW ON DEEPARTSOUNDS / Link in Bio"

## Replacing the Audio

The video ships with a silent AAC track. To add your audio:

```bash
# Extract your 3 audio windows and crossfade, then mux:
ffmpeg -i bjak_passions_journey_reel_60s.mp4 -i your_mastered_audio.aac \
  -c:v copy -c:a copy -map 0:v -map 1:a -shortest output.mp4
```
