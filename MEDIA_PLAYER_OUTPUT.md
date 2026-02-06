# Voice Assistant External Media Player Output

This document explains the feature that allows routing voice assistant TTS (text-to-speech) responses to a Home Assistant media player instead of the device's built-in speaker.

## Background

The Voice PE's built-in speaker is small and not ideal for all environments. ESPHome's `voice_assistant` component has a `media_player` configuration field, but this only accepts an **ESPHome-local media player component ID** — it cannot reference a Home Assistant media player entity directly. When TTS audio is received, the voice assistant calls the local media player's C++ API to play the URL as an announcement.

To route audio to an external Home Assistant media player (e.g., a Sonos speaker, Google Home, or any other HA media player entity), we intercept the TTS URL from the voice assistant pipeline and forward it to Home Assistant via a service call.

## New Entities

Two new configuration entities are exposed to Home Assistant on the Voice PE device:

### 1. Assistant audio output (Select)

- **Entity type:** `select` (dropdown)
- **ID:** `assistant_audio_output`
- **Icon:** `mdi:speaker`
- **Category:** Config
- **Options:**
  - `Built-in speaker` (default) — TTS plays through the device speaker as normal
  - `Home Assistant media player` — TTS is forwarded to the media player specified in the text entity below
- **Persists across reboots:** Yes (`restore_value: true`)

### 2. Media player entity (Text)

- **Entity type:** `text` (free-form text input)
- **ID:** `ha_media_player_entity`
- **Icon:** `mdi:cast-audio`
- **Category:** Config
- **Purpose:** Enter the full entity ID of the target Home Assistant media player (e.g., `media_player.living_room_speaker`)
- **Persists across reboots:** Yes (`restore_value: true`)

## How It Works

### The problem

The `voice_assistant` component automatically sends TTS audio to its configured `media_player` (the local `external_media_player` speaker_source component). There is no built-in way to redirect this to a Home Assistant media player entity.

### The solution

We intercept the TTS URL at two points in the voice assistant pipeline and forward it to the target HA media player via a `homeassistant.service` call:

#### 1. Streaming TTS (`on_intent_progress`)

Modern HA voice pipelines use streaming TTS, where the response URL arrives via the `on_intent_progress` trigger. When the `x` variable is non-empty, it contains the streaming TTS URL. The routing script is called here to catch this path.

#### 2. Non-streaming TTS (`on_tts_end`)

For traditional (non-streaming) TTS responses, the URL arrives via `on_tts_end`. The same routing script is called here as a fallback.

#### The routing script (`route_tts_to_ha_media_player`)

When called, the script checks three conditions:

1. The "Assistant audio output" select is set to "Home Assistant media player"
2. The "Media player entity" text field is not empty
3. The `tts_sent_to_external` flag is `false` (prevents double-routing)

If all conditions are met, the script:

1. Sets the `tts_sent_to_external` flag to `true`
2. Stops the local media player's announcement playback (since the voice assistant already sent the URL to the local speaker)
3. Calls `homeassistant.service` → `media_player.play_media` with:
   - `entity_id`: The value from the text entity
   - `media_content_id`: The TTS URL
   - `media_content_type`: `music`

#### Reset on pipeline end (`on_end`)

When the voice assistant pipeline finishes, the `tts_sent_to_external` flag is reset to `false`, ready for the next interaction.

### What stays on the built-in speaker

Only voice assistant TTS responses are affected by this setting. All other audio continues to play through the built-in speaker:

- Button press sounds
- Wake word confirmation sound
- Timer finished alerts
- Mute/unmute sounds
- Audio jack plug/unplug sounds
- Factory reset sounds
- Easter egg sounds
- Media playback (music, podcasts, etc.)

## Setup Instructions

1. Flash the updated firmware to your Voice PE device
2. In Home Assistant, go to **Settings → Devices & Services → ESPHome** and find your Voice PE device
3. Open the device page and look for the new configuration entities
4. Set **"Assistant audio output"** to **"Home Assistant media player"**
5. In **"Media player entity"**, enter the full entity ID of your target speaker (e.g., `media_player.kitchen_speaker`)
6. Ask your voice assistant a question — the response should play on the specified media player

To switch back to the built-in speaker, change the dropdown back to **"Built-in speaker"**.

## Technical Details

### Components modified

All changes are in `home-assistant-voice.yaml`:

- **`globals`** section: Added `tts_sent_to_external` flag
- **`text`** section (new): Added `ha_media_player_entity` template text entity
- **`select`** section: Added `assistant_audio_output` template select entity
- **`script`** section: Added `route_tts_to_ha_media_player` script
- **`voice_assistant`** section:
  - `on_intent_progress`: Added call to routing script
  - `on_tts_end` (new): Added call to routing script
  - `on_end`: Added flag reset

### Why `data_template` and `variables`?

The `homeassistant.service` call uses `data_template` with `variables` because both the entity ID and the TTS URL are dynamic values determined at runtime. The `variables` block evaluates lambdas on the ESPHome device, and the results are interpolated into the `data_template` Jinja2 expressions before being sent to Home Assistant.

### Why both `on_intent_progress` and `on_tts_end`?

- **Streaming TTS** (the common modern path): The URL arrives via `on_intent_progress` and the voice assistant immediately begins playing it through the local media player. We must intercept here to minimize audio leaking from the built-in speaker.
- **Non-streaming TTS** (fallback path): The URL arrives via `on_tts_end`. This covers older or non-streaming pipeline configurations.

The `tts_sent_to_external` flag ensures that if both triggers fire for the same response, the audio is only sent to the external media player once.

### Known limitations

- There may be a very brief moment of audio from the built-in speaker before it is stopped, since the voice assistant sends the URL to the local media player before our automation can intercept it.
- The text input for the media player entity ID requires manual entry. ESPHome cannot dynamically query Home Assistant for available media player entities at the firmware level.
- If the specified media player entity ID is invalid or the media player is unavailable, the service call will fail silently and no audio will play.
