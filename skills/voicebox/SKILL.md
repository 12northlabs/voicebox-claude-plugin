---
name: voicebox
description: Speak text aloud, make voice-overs, narration and multi-voice audiobooks, add effects, pick the best take, clone a voice from a recording, and transcribe audio with the self-hosted Voicebox server through its MCP tools (speak, get_speech, retake, apply_effects, create_story, export_story, create_cloned_voice, transcribe and others). Use when the user asks for speech, a voice, text-to-speech, an audio file or audiobook of some text, a cloned voice, or a transcript of a recording.
---

# Using Voicebox

Voicebox is a self-hosted text-to-speech and transcription server. Its MCP tools fall into six groups:

- Speech: `list_voices`, `speak`, `get_speech`, `cancel_speech`.
- Takes and effects: `retake`, `list_takes`, `choose_take`, `apply_effects`.
- Stories: `create_story`, `add_to_story`, `get_story`, `edit_story_item`, `remove_story_item`, `export_story`.
- Cloning: `create_cloned_voice`.
- Transcription: `transcribe`.
- GPU: `gpu_status`, `unload_voice_engines`.

No tool deletes a voice, a story or a generation. Deleting stays in the Voicebox web UI. The server's voice engines share one GPU with resident language models, and both stay loaded together.

## Workflow

1. Call `list_voices` once per session. Pick a voice from the names it returns; `speak` matches the name exactly.
2. Choose the engine from the voice's type (next section). For a preset or designed voice, leave `engine` empty.
3. Write the text for that engine (see "Writing the text").
4. Call `speak`. It waits up to 15 minutes. When the audio is ready it returns `status: "completed"` with `url`, `duration_seconds`, `engine`, `voice`, `language`, `expires_unix` and `generation_id`. If the wait ends first, it returns `status: "running"` and the `generation_id`; call `get_speech` with that id every minute or so until it completes. Voicebox keeps generating in the meantime.
5. Save the audio for the user with `curl -fsSL -o <name>.mp3 '<url>'`. Quote the URL. The link works for 24 hours and needs no key. Keep the `generation_id`: `get_speech` renews an expired link, and the takes, effects and story tools all start from it.
6. For a transcript, read the file and pass it base64-encoded to `transcribe`, at most 10 MB decoded. In a shell, `base64 -w0 file.wav` gives the string. Set `language` when you know it.

## Voice types and engines

Each profile from `list_voices` has a `type`. The type decides which engines can speak it.

| Type | Engines that work | What to pass |
| ---- | ----------------- | ------------ |
| `preset` | only its `preset_engine` (`kokoro` or `qwen_custom_voice`) | no `engine` |
| `designed` | only `qwen_voice_design` | no `engine` |
| `cloned` | `qwen`, `luxtts`, `chatterbox`, `chatterbox_turbo`, `tada`, `omnivoice` | `engine` to choose; empty gives the profile's `default_engine`, else `qwen` |

A wrong pairing fails or sounds wrong. Never send `kokoro` with a cloned voice, or `qwen` with a preset.

To make a new cloned voice, see "Cloning a voice" below.

## Choosing an engine

| Need | Choose |
| ---- | ------ |
| Fast, clean English or other narration, no special emotion | a `Kokoro` preset. `Kokoro Heart` is the strongest English voice. |
| A named Qwen speaker, or emotion and style through `instruct` | a `Qwen` preset (`qwen_custom_voice`), size `1.7B` |
| Laughs, sighs or other sounds inside English text | a cloned voice with `chatterbox_turbo` |
| A language that no preset covers, such as Arabic | a cloned voice with `chatterbox` or `omnivoice` |
| The closest match to a cloned speaker in a supported language | a cloned voice with `qwen` (`1.7B`) |

Preset voices and their languages:

- Kokoro: English (`af_`/`am_` American, `bf_`/`bm_` British voices, shown as `Kokoro Heart`, `Kokoro Emma`, `Kokoro George` and so on), Spanish, French, Hindi, Italian, Portuguese, Japanese and Mandarin. The Mandarin Kokoro voices are weak; prefer a Qwen speaker for Chinese.
- Qwen CustomVoice: `Qwen Ryan` and `Qwen Aiden` (English), `Qwen Vivian`, `Qwen Serena`, `Qwen Uncle Fu`, `Qwen Dylan` and `Qwen Eric` (Chinese), `Qwen Ono Anna` (Japanese), `Qwen Sohee` (Korean). Any Qwen speaker can speak the other Qwen languages, with an accent.

Languages by engine:

- `qwen`, `qwen_custom_voice`, `qwen_voice_design`: zh, en, ja, ko, de, fr, ru, pt, es, it.
- `luxtts`, `chatterbox_turbo`: English only.
- `chatterbox`: 23 languages, including ar, da, de, el, es, fi, fr, he, hi, it, ja, ko, ms, nl, no, pl, pt, ru, sv, sw, tr and zh.
- `tada`: English at `1B`. `3B` adds ar, zh, de, es, fr, it, ja, pl and pt; its non-English quality is unverified.
- `omnivoice`: many languages, including Arabic.
- `kokoro`: en, es, fr, hi, it, pt, ja, zh.

Always pass `language` when the text is not English. The `language` must be one the engine speaks.

## Writing the text

- Write the words exactly as they should be heard. Spell out symbols, units and abbreviations that read badly ("3 km" becomes "three kilometres"; "e.g." becomes "for example").
- Use punctuation for pacing. A comma gives a short pause, a full stop a longer one, and a paragraph break a longer one still.
- One `speak` call takes up to 50,000 characters and returns one file. Voicebox splits the text into chunks itself, 800 characters by default, and crossfades them for 50 ms. `max_chunk_chars` (100 to 5,000) and `crossfade_ms` (0 to 500) change those values, and `normalize` evens the loudness (on by default).
- For a reading longer than 50,000 characters, split at chapter or paragraph boundaries and call `speak` once per part with the same voice, engine and `seed`. Then join the parts with a story (below), or give the user the files in order.
- Kokoro sounds best with sentences of moderate length.
- Set `seed` to an integer when the user may want the same reading again.

### Emotion and style

- `instruct` is a plain-language direction, such as "speak slowly and warmly" or "excited, a little breathless". Only three engines read it:
  - `qwen_custom_voice` (the Qwen presets), best at `1.7B`.
  - `qwen_voice_design`, which adds it to the voice's design prompt.
  - `omnivoice`, which accepts only short attribute words such as "female, low pitch, british accent".
- Every other engine ignores `instruct`. For those, carry emotion with word choice and punctuation.
- Inline sound tags work only with two engines:
  - `chatterbox_turbo`: `[laugh]`, `[chuckle]` and `[cough]` are documented. Its tokenizer also lists `[sigh]`, `[gasp]`, `[clear throat]`, `[groan]`, `[sniff]` and `[shush]`, which are untested.
  - `omnivoice`: tags such as `[laughter]` and `[sigh]`, untested.
  Other engines read a tag aloud as words, so leave tags out for them.

### Personality

A profile with `has_personality: true` can rewrite text in character through a small language model. `speak` sends the text as written, so the wording stays exact.

## Why a reading sounds flat

Preset and designed voices speak in a narrow pitch range, and stronger `instruct` text widens it only a little. Writing extra ellipses and exclamation marks into the text tends to sound forced. A cloned voice takes on much of the way its sample speaks, so for an expressive reading, clone a voice from an expressive recording and speak with it on the `qwen` engine. For several characters, give each speaker its own voice and join the parts in a story. When a reading sounds flat, say so plainly and offer these options; do not keep adding direction.

## Takes and effects

- `retake(generation_id)` speaks the same text again with a new seed. The new take becomes the default, and the earlier takes stay.
- `list_takes(generation_id)` lists every take with its label, its effects, whether it is the default, and a 24-hour WAV link. Let the user listen and say which take they want.
- `choose_take(generation_id, version_id)` makes that take the default. `get_speech` and stories then use it.
- `effects` on `speak`, or `apply_effects(generation_id, effects)` on a finished generation, applies a chain of `{type, params}` entries in order. The types are `reverb`, `delay`, `chorus`, `compressor`, `gain`, `highpass`, `lowpass` and `pitch_shift`; the tool description lists each parameter's range and default. `apply_effects` adds a new take, so the original stays playable.
- Starting points, to adjust by ear: a little reverb (`room_size` 0.3, `wet_level` 0.15) for a room; `lowpass` near 6,000 Hz for a warmer, softer voice; `compressor` for an even level in long narration.

## Stories: multi-voice readings and audiobooks

A story is a timeline that places generations on tracks and exports them as one file.

1. Speak each part with its voice, one `speak` call after another. Keep each `generation_id`.
2. `create_story(name)`, then `add_to_story(story_id, generation_id)` for each part in reading order. Without `start_time_ms`, an item goes 200 ms after the last item on its track (track 0 by default).
3. `get_story` shows each item's start, track, trim, volume and pinned take. `edit_story_item` moves an item, trims it, sets its volume (0 to 2) or pins a take. Fields you leave out keep their values. `remove_story_item` takes an item off the timeline but keeps the generation.
4. `export_story(story_id, format, chapters)` returns a 24-hour link. The format is `mp3`, `wav` or `m4b`. `chapters: true` gives one chapter per item in MP3 and M4B, which suits an audiobook. The mix is built when the link is fetched, so a long story takes a while to download.

For a pause longer than 200 ms between parts, set `start_time_ms` yourself.

## Cloning a voice

`create_cloned_voice(name, audio_base64, reference_text, language, audio_format, description)` makes a new cloned voice.

- The recording must be one speaker, 2 to 30 seconds long, at most 10 MB, and not near-silent. Aim for 20 to 30 seconds of clean speech with no music. Trim a longer file first, for example with `ffmpeg -i in.wav -t 28 out.wav`.
- `reference_text` must be the exact words in the recording. When you do not have them, run `transcribe` on the same clip first and use its text.
- The name must be new. A name that already exists is refused, so the tool never changes an existing voice. If Voicebox refuses the recording, no voice is left behind; fix the recording and call again.
- The voice tends to speak the way its sample does. For an expressive narrator, use a recording with real rise and fall in it, not a flat read.
- Clone only a voice the user has the right to use: their own, or one whose owner or licence allows it.
- After creating it, call `list_voices`, then `speak` with the new name and `engine: "qwen"` for the closest match.

## Stopping a generation

`cancel_speech(generation_id)` stops a queued or running generation; it deletes nothing. Use it when the user changes their mind about a long reading, so later calls do not wait behind it. The cancelled `speak` call returns an error.

## Sharing the GPU

The voice engines and the server's language models stay loaded at the same time. A loaded language model does not block `speak` or `transcribe`, so never ask the user to unload one.

Keep the voice engine loaded until the whole job is done. Unloading between parts of one job makes the next call load the engine again, which adds time. When the job is finished, call `unload_voice_engines` to return the memory. `gpu_status` shows which voice engines and language models hold memory now.

One generation runs at a time. Make `speak`, `retake` and `apply_effects` calls one after another, never in parallel.

## Errors

- "no voice named ...": call `list_voices` and use an exact name.
- The text is over 50,000 characters: split it.
- A `transcribe` error about a model download: Whisper is fetching its model; try once more after a minute.
- The audio link returns 403: it has expired or was altered. Call `get_speech` with the `generation_id` for a fresh link, or `export_story` again for a story.
- `speak` returned `status: "running"`: the reading is still being generated. Call `get_speech` later; do not call `speak` again with the same text.
