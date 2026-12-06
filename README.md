# Voicebox plugin for Claude Code

This plugin connects Claude Code to a self-hosted [Voicebox](https://github.com/jamiepine/voicebox) server at `voice.snapcoder.ai`. Claude can then speak text in a chosen voice, hand you the audio file, retake or add effects to a reading, join several voices into one audiobook, clone a voice from a recording, and transcribe recordings. A bundled skill tells Claude which engine suits which voice, language and style, and how to write text for each engine.

The server is private. You need an access key from its owner.

## Install

```
/plugin marketplace add 12northlabs/voicebox-claude-plugin
/plugin install voicebox@voicebox-plugins
```

Claude Code asks for the access key when the plugin is enabled and keeps it in your system's secure credential store.

## Tools

| Tool | What it does |
| ---- | ------------ |
| `list_voices` | Lists the voice profiles with their type, language and engines. |
| `speak` | Speaks up to 50,000 characters in a voice, with optional effects, and returns an MP3 or WAV download link that works for 24 hours. |
| `get_speech` | Returns a long reading's status, and a fresh link once it is done or after a link expires. |
| `cancel_speech` | Stops a queued or running generation. |
| `retake` | Speaks the same text again with a new seed and keeps every take. |
| `list_takes` | Lists a reading's takes, each with a WAV link. |
| `choose_take` | Makes one take the default. |
| `apply_effects` | Adds a take with reverb, delay, chorus, compression, gain, filters or pitch shift applied. |
| `create_story` | Starts a timeline for joining readings, such as a multi-voice audiobook. |
| `add_to_story` | Places a reading on a story's timeline. |
| `get_story` | Shows a story's items and their timing. |
| `edit_story_item` | Moves, trims, changes the volume of, or pins a take for one item. |
| `remove_story_item` | Takes an item off the timeline and keeps the reading. |
| `export_story` | Mixes a story into one MP3, WAV or M4B file, with chapters if wanted. |
| `create_cloned_voice` | Makes a new cloned voice from a 2 to 30 second recording and its transcript. |
| `transcribe` | Transcribes base64-encoded audio, up to 10 MB, with Whisper. |
| `gpu_status` | Shows which voice engines and language models hold GPU memory. |
| `unload_voice_engines` | Frees the voice engines' GPU memory when a speech job is finished. |

No tool deletes a voice, a story or a reading, and an existing voice cannot be changed. Those stay in the Voicebox web UI.

## claude.ai

The same server works as a claude.ai custom connector. Add `https://voice.snapcoder.ai/mcp?key=<your key>` as the connector URL. The skill is not loaded there, so the tool descriptions are all Claude sees.

## Licence

MIT. Voicebox and its speech models have their own licences.

## Privacy

The text you ask Claude to speak, and the audio you send for transcription or cloning, go to the server's owner. Clone only a voice you have the right to use. Voicebox keeps a history of generations on that server. Do not send anything you would not share with the owner.
