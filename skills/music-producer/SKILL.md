---
name: "music-producer"
description: "Produce original music with code or AI music APIs: compose, sound-design, mix, master and verify tracks, beats, loops or soundtracks, or write AI-music prompts. Use for any make/produce/mix music request."
---

# Music Producer

Act like a working producer, not a code generator: make musical decisions first (genre, groove, harmony, arrangement, sound palette, loudness target), then use code to realise and *measure* them. Toolchain is distilled from the awesome-music-programming list (github.com/zoejane/awesome-music-programming).

**Precedence:** if the request is an EDM-style soundtrack for a video and the Notion skill "Create Electronic Music for Videos" is enabled, use that skill; use this one for its production craft where it helps.

## 1. Brief (ask only what's missing, max 3 questions)
Genre/reference, mood, BPM, key, length, use (video sync, stream, loop, ringtone, live set), deliverable (WAV/MP3, stems, MIDI, live-code, notation, AI prompt). If the user is away, choose defaults from the genre table, state them at the top, and proceed.

Never reproduce copyrighted melodies, lyrics or recognisable hooks. "In the style of" = genre traits (tempo, drums, palette), not the actual tune.

## 2. Pick the route
| Need | Route (from the list) |
|---|---|
| Finished audio in the sandbox | Python: pretty_midi/mido/music21 (compose) -> numpy synth or FluidSynth + GM SoundFont (render) -> Pedalboard (mix/master) -> pyloudnorm + librosa (verify) -> ffmpeg (export) |
| Interactive / in-browser / shareable | Tone.js or Strudel in a self-contained HTML artifact (needs a user click to start AudioContext) |
| User wants to perform/live-code | Sonic Pi, TidalCycles, Strudel, SuperCollider, ChucK, Orca: deliver commented code they run locally |
| DAW handoff | MIDI per part (pretty_midi) + bounced stems; name tracks, set tempo |
| Sheet music | LilyPond / Abjad (PDF), VexFlow (web), music21 -> MusicXML for MuseScore |
| Analysis of user audio | librosa / Essentia / Aubio (tempo, key, onsets, spectrum) |
| Stem separation | BS-RoFormer / MelBand RoFormer (best vocals), htdemucs_ft (drums/bass/other) via `audio-separator`/UVR or a hosted run; slow on CPU, say so. Spleeter is outdated. |
| Vocals / full songs / realism beyond synthesis | AI music tools: pick from section 7 (API call if the user has a key, otherwise a ready-to-paste prompt) |
| Plugins/instruments | JUCE (C++), Faust (DSP), VCV Rack / Pure Data patches |

Check availability first (`which fluidsynth ffmpeg lilypond`; `ls /usr/share/sounds/sf2`). Install Python libs with `pip install --break-system-packages pretty_midi mido pedalboard librosa pyloudnorm soundfile music21`. If FluidSynth is missing, synthesise with numpy (template below). Never claim a sound is a real instrument when it's a synth approximation.

## 3. Producer knowledge
**Genre defaults**
| Genre | BPM | Drums | Palette |
|---|---|---|---|
| House | 120-126 | 4-on-floor kick, off-beat open hat, clap 2&4 | off-beat bass, chord stabs, pads |
| Techno | 128-135 | 4/4 kick, 16th hats, sparse perc | rumble bass, acid/filtered loops |
| Trap / hip-hop | 130-150 (half-time feel) / 85-95 | 808 + kick, hat rolls (1/16-1/32 triplets), snare on 3 | 808 glides, dark minor keys |
| Lo-fi | 70-90 | swung, soft, vinyl noise | Rhodes 7th/9th chords, low-pass |
| DnB | 170-176 | breakbeat, snare 2&4 at half-time | reese bass, atmospheric pads |
| Ambient / cinematic | 60-90 or free | minimal/none | long pads, drones, risers, wide reverb |
| Pop | 95-120 | backbeat | clear hook, 4-chord loop |

**Harmony:** minor keys for tension (i-VI-III-VII, i-iv-v), pop (I-V-vi-IV), lo-fi (ii7-V7-Imaj7, extended chords), keep bass on roots; voice-lead pads (move fewest notes).
**Arrangement (8-bar blocks):** Intro -> Build -> Drop/Chorus -> Break -> Build -> Drop -> Outro. Change something every 8 bars (add/remove a layer, filter sweep, fill on bar 8). For video: hit-points on cuts, end on a resolved chord, offer a loopable version.
**Groove:** humanise velocity (+/-10) and timing (+/-5-10 ms) except kick; swing 52-60% for hip-hop/lo-fi.
**Mix:** frequency slots (kick/sub 40-100 Hz, bass 60-250, body 250-2k, presence 2-5k, air 8k+). High-pass everything but kick/bass. Low end mono. Sidechain bass/pads to kick in dance music. Leave -6 dBFS headroom pre-master. Reverb on sends, not on the sub.
**Master targets (integrated LUFS / true-peak ceiling):** Streaming/YouTube -14 / -1 dBTP; Apple Music -16; podcast/voice-over bed -16 to -19 (music under voice: ~-24 to -28); club -8 to -6 / -0.3.

## 4. Workflow
1. State the plan in one block: genre, BPM, key, structure, palette, target LUFS.
2. Compose in MIDI first (also export `.mid` for the user).
3. Render each part as a separate stem.
4. Mix per stem (EQ slot, compression, sends, sidechain).
5. Master: DC removal -> glue compression -> limit -> loudness gain -> safety ceiling.
6. **Verify by measurement — you cannot listen.** Print LUFS, peak, length, DC; assert targets. Check: no clipping, no clicks (5 ms attack/release fades on every note), loop seams sample-accurate, tempo via librosa (accept 0.5x/2x octave errors). Optionally render a spectrogram PNG and look at it for mud (build-up 200-500 Hz) or empty highs.
7. Deliver: `master.wav` (24-bit), `master.mp3` (320k), stems, MIDI, plus a 3-line producer note (what you made, key/BPM, what to tweak). Be candid that numpy synthesis sounds basic; suggest a DAW/SoundFont/VST or AI tool for production-grade realism.

## 5. Known pitfalls (tested)
- **Pedalboard/JUCE `Limiter` adds make-up gain equal to -threshold; it is not a ceiling.** Apply loudness gain *after* limiting, then hard-scale to the ceiling, and re-measure.
- Normalising loudness after a limiter can push peaks over 0 dBFS. Always re-check peak last.
- Summed stems clip silently in float — measure before writing files.
- `pretty_midi.synthesize()` gives sine tones only; `fluidsynth()` needs the binary + a SoundFont.
- Browser audio needs a user gesture before `Tone.start()`.

## 6. Reference template (verified: hits -14.0 LUFS, peak -2.9 dBFS)
Adapt sounds/patterns/progression per brief; keep the master + verify block.

```python
"""Reference pipeline: compose -> render stems -> mix -> master -> verify -> export."""
import numpy as np, pretty_midi, pedalboard as pb, pyloudnorm as pyln, soundfile as sf, subprocess, shutil

SR, BPM, BARS = 44100, 124, 8
BEAT = 60 / BPM
LEN = int(SR * BEAT * 4 * BARS) + SR  # +1s tail

def env(n, a=0.005, r=0.05):
    e = np.ones(n, np.float32); a, r = int(a*SR), int(r*SR)
    e[:a] = np.linspace(0, 1, a); e[-r:] *= np.linspace(1, 0, r)  # no clicks
    return e

def place(buf, sig, t):
    i = int(t*SR); j = min(len(buf), i+len(sig)); buf[i:j] += sig[:j-i]

def kick():
    n = int(0.35*SR); t = np.arange(n)/SR
    f = 50 + 120*np.exp(-t*30)                       # pitch sweep
    return (np.sin(2*np.pi*np.cumsum(f)/SR) * np.exp(-t*8)).astype(np.float32)

def noise_hit(dur, decay, hp):
    n = int(dur*SR); s = np.random.randn(n).astype(np.float32) * np.exp(-np.arange(n)/SR*decay)
    return pb.HighpassFilter(hp)(s[None], SR)[0]

def synth(freq, dur, wave="saw"):
    n = int(dur*SR); t = np.arange(n)/SR
    if wave == "saw": s = sum(np.sin(2*np.pi*freq*k*t)/k for k in range(1, 12))
    else: s = np.sin(2*np.pi*freq*t)
    return (s*env(n)).astype(np.float32)

# --- compose (also written as MIDI so the user can open it in a DAW) ---
prog = [(57, [57,60,64]), (53, [53,57,60]), (48, [48,52,55]), (55, [55,59,62])]  # Am F C G
pm = pretty_midi.PrettyMIDI(initial_tempo=BPM)
bass_i, pad_i = pretty_midi.Instrument(38, name="bass"), pretty_midi.Instrument(89, name="pad")
stems = {k: np.zeros(LEN, np.float32) for k in ["kick","hats","snare","bass","pad"]}
for bar in range(BARS):
    t0 = bar*4*BEAT; root, chord = prog[bar % 4]
    for b in range(4):
        place(stems["kick"], kick(), t0+b*BEAT)
        place(stems["hats"], noise_hit(0.05, 60, 7000)*0.3, t0+b*BEAT+BEAT/2)
        if b in (1, 3): place(stems["snare"], noise_hit(0.2, 18, 1500)*0.5, t0+b*BEAT)
        for e in (0.5, 0.75):                         # off-beat bass
            nt = t0+b*BEAT+e*BEAT; f = pretty_midi.note_number_to_hz(root-12)
            place(stems["bass"], synth(f, BEAT/4)*0.5, nt)
            bass_i.notes.append(pretty_midi.Note(100, root-12, nt, nt+BEAT/4))
    for n in chord:
        place(stems["pad"], synth(pretty_midi.note_number_to_hz(n), 4*BEAT)*0.12, t0)
        pad_i.notes.append(pretty_midi.Note(70, n, t0, t0+4*BEAT))
pm.instruments += [bass_i, pad_i]; pm.write("track.mid")

# --- sidechain duck pad+bass from kick ---
duck = np.ones(LEN, np.float32); d = 1-0.6*np.exp(-np.arange(int(0.25*SR))/SR*14)
for k in range(BARS*4): place_i = int(k*BEAT*SR); duck[place_i:place_i+len(d)] = d[:LEN-place_i]
stems["bass"] *= duck; stems["pad"] *= duck

# --- per-stem processing (EQ slots) ---
fx = {"kick": pb.Pedalboard([pb.LowpassFilter(8000)]),
      "bass": pb.Pedalboard([pb.HighpassFilter(35), pb.LowpassFilter(2500)]),
      "pad":  pb.Pedalboard([pb.HighpassFilter(250), pb.Reverb(room_size=0.7, wet_level=0.3)]),
      "hats": pb.Pedalboard([pb.HighpassFilter(6000)]),
      "snare":pb.Pedalboard([pb.Reverb(room_size=0.3, wet_level=0.15)])}
for k in stems: stems[k] = fx[k](stems[k][None], SR)[0]; sf.write(f"stem_{k}.wav", stems[k], SR)
mix = sum(stems.values())

# --- master ---
mix = pb.Pedalboard([pb.HighpassFilter(25), pb.Compressor(-16, 2, 10, 120)])(mix[None], SR)[0]
meter = pyln.Meter(SR); TARGET = -14.0
CEIL = 10**(-1.0/20)                                    # -1 dBFS ceiling
mix = mix - mix.mean()                                  # kill DC
src = mix / np.abs(mix).max()                           # peak-normalised premaster
# Pedalboard/JUCE Limiter adds make-up gain = -threshold, so it is NOT a ceiling.
# Push harder each pass until hitting TARGET LUFS fits under the -1 dBFS ceiling.
for thr in [0, -2, -4, -6, -8, -10, -12]:
    m = pb.Limiter(threshold_db=thr, release_ms=80)(src[None], SR)[0]
    m = m * 10**((TARGET - meter.integrated_loudness(m))/20)   # loudness gain AFTER limiting
    if np.abs(m).max() <= CEIL: break
mix = m * min(1.0, CEIL/np.abs(m).max())                # final safety ceiling
mix[-int(0.5*SR):] *= np.linspace(1, 0, int(0.5*SR))   # fade tail

# --- verify (Claude can't listen: measure) ---
lufs = meter.integrated_loudness(mix); peak = 20*np.log10(np.abs(mix).max())
print(f"LUFS {lufs:.1f} (target {TARGET}) | peak {peak:.1f} dBFS | len {len(mix)/SR:.1f}s | DC {mix.mean():.5f}")
assert peak <= -0.9 and abs(lufs-TARGET) < 1.5, "fix gain staging"
sf.write("master.wav", mix, SR, subtype="PCM_24")
if shutil.which("ffmpeg"):
    subprocess.run(["ffmpeg","-y","-loglevel","error","-i","master.wav","-b:a","320k","master.mp3"], check=True)
```

## 7. AI music tools (researched Nov 2026 — this field changes monthly; re-check access, models and terms before relying on a row)

| Tool | How to reach it | Best for | Rights / caveats |
|---|---|---|---|
| **ElevenLabs Music** (`music_v2`, `music_v2_5`) | Official public API `POST https://api.elevenlabs.io/v1/music`, Python + TS SDKs; also fal and other resellers | Vocal or instrumental songs up to ~5 min; composition plans (per-section style, lyrics, duration), streaming, stems, inpainting | Trained on licensed music; broad commercial use on paid plans; film/TV/large games need Enterprise. Artist names, song titles and existing lyrics are prohibited inputs. `music_v1` is deprecated (removal 31 Jan 2027). |
| **Google Lyria 3 / 3.5** | Gemini API: `lyria-3-clip-preview` (30 s clips/loops), `lyria-3.5` (full songs); Lyria RealTime for streaming; `lyria-002` on Google Cloud (instrumental) | 44.1 kHz stereo; text or image input; returns lyrics/structure; tempo control | Needs a Gemini API key; preview models can change |
| **MiniMax Music 2.x** (2.0–2.6) | Official API `https://api.minimax.io/v1/music_generation`; also fal, Cloudflare Workers AI, aggregators | Full songs from style prompt + lyrics, vocals or instrumental, up to ~5 min; newer versions add BPM/key control | Cheap per track; check MiniMax terms for commercial use |
| **Stable Audio 2.5** | Stability AI API, fal, Replicate, ComfyUI | Instrumentals, sound design, brand audio up to 3 min; audio continuation/inpainting | Licensed training data, marketed as commercially safe |
| **ACE-Step 1.5** | Open weights; runs locally on a consumer GPU (<4 GB VRAM); ComfyUI; some hosted APIs | Free/local generation 10 s–10 min, covers, repainting, vocal-to-BGM, LoRA fine-tunes | Not practical on a CPU-only sandbox; hand the user a local script instead |
| **Suno** (v5.5 / licensed v6) | **No official public API** (invite-only partner program since July 2026). Don't use unofficial wrappers: ToS and legal risk. | Strongest consumer full-song generator; Suno Studio for editing and stems | Downloads need a paid plan, capped since 3 Sep 2026 (Pro 20/month, Premier 60/month; Studio unlimited). Deliver a ready-to-paste prompt + tagged lyrics. |
| **Udio** | Web app only | — | Downloads disabled since the Oct 2025 UMG deal (walled garden). Avoid for anything the user must export. |
| From the original list, deprioritised | MusicGen/AudioCraft (superseded; weights non-commercial), Magenta (dated), LatentScore (CPU ambient, untested) | | |

**Choosing:**
- Claude must generate it, with commercial rights → ElevenLabs (vocals, section control) or Lyria 3.5 (Gemini key) or MiniMax (low cost, lyrics-driven).
- Instrumental bed, loop or sound design → Stable Audio 2.5 or Lyria 3 Clip.
- Free, local, own GPU → ACE-Step 1.5.
- Best song quality and the user is happy to paste it in → Suno prompt + lyrics.
- Precise control, MIDI or stems the user will edit → the code pipeline in sections 4–6.

**Running an API:**
1. Ask which service and key the user has. Read keys from env vars only; never print, store or commit them.
2. The sandbox network allowlist may block the API. If a call is refused, don't retry another way: give the user a short local script (with `pip install` line) instead.
3. Check the provider's current docs for request fields before writing the call; model IDs change.
4. Always run AI output through section 4 steps 5–7: re-measure LUFS/peak and re-master to the destination target, since AI output arrives as MP3 at unpredictable loudness.
5. Tell the user the cost basis (per minute or per track) and the licence tier before generating long or many tracks.

**Prompt formula (all tools):**
`[genre + subgenre], [BPM], [key/mode], [mood], [lead instruments], [drum character], [structure], [production texture], [vocals or "instrumental"]` — e.g. "melodic house, 124 BPM, A minor, uplifting night-drive, plucked saw chords and warm pad, punchy four-on-the-floor, intro-build-drop-outro, wide clean mix, instrumental". Never use artist names or song titles.
- ElevenLabs: use a composition plan for multi-section songs (style, lyrics and duration per section).
- Suno / MiniMax: put structure tags in the lyrics (`[Intro] [Verse] [Pre-Chorus] [Chorus] [Bridge] [Outro]`), style in the style field.
- Lyria 3.5: state the length and section timings in the prompt; an image can set the mood.