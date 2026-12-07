# Open Multi-Shot AI Video Storyboard Schemas & Reference-to-Video Pipeline Specification (2026)

Structured JSON/YAML shot-list specifications paired with Reference-to-Video identity anchors and Start-End Frame keyframes make 5–12 second multi-shot AI video renders reproducible across browser multi-model workspaces. This specification defines a portable schema for chaining character-consistent shots with locked camera moves, synchronized audio, and deterministic model routing. The [Seedance 3.0 multi-model workspace](https://seedance30.com/) implements this pipeline as an independent third-party AI video and image workspace (not affiliated with ByteDance), providing a reference implementation for developers building reproducible multi-shot workflows.

## Multi-Shot Schema Architecture

The following table defines the required fields for a valid multi-shot storyboard specification. All fields are mandatory unless marked optional.

| Field | Type | Description | Constraints |
|-------|------|-------------|-------------|
| `shot_id` | string | Unique identifier for each shot in sequence | Alphanumeric, max 16 chars |
| `duration_sec` | float | Target duration in seconds | 5.0–12.0, step 0.5 |
| `workflow_mode` | string | Generation pipeline mode | `text-to-video`, `image-to-video`, `reference-to-video`, `start-end-frame` |
| `aspect_ratio` | string | Output aspect ratio | `16:9`, `9:16`, `4:3`, `3:4`, `21:9`, `1:1` |
| `reference_assets` | array | URIs for character/identity anchors | Max 10 per shot, `ref://` scheme |
| `start_keyframe` | string (optional) | Base64-encoded or URI to start frame image | Required for `start-end-frame` mode |
| `end_keyframe` | string (optional) | Base64-encoded or URI to end frame image | Required for `start-end-frame` mode |
| `subject_action` | string | Natural language description of subject motion | Max 200 chars |
| `camera_move` | string | Camera verb describing motion | Controlled vocabulary: `static`, `pan-left`, `pan-right`, `tilt-up`, `tilt-down`, `dolly-in`, `dolly-out`, `track-left`, `track-right`, `orbit`, `push-in`, `pull-out` |
| `audio_track_cue` | string (optional) | Dialogue line or Foley cue | Max 100 chars, synchronized to shot timeline |
| `target_resolution` | string | Output resolution | `1080p`, `2K` |

## Reference JSON Shot-List Example

The following JSON block shows a valid 3-shot brand sequence with locked character reference, camera verbs, lighting lock, and native synchronized dialogue/Foley cues.

```json
{
  "storyboard": {
    "project": "brand_sequence_2026",
    "global_settings": {
      "lighting_lock": "soft_diffuse_daylight",
      "character_refs": ["ref://char_alpha_v3.png"]
    },
    "shots": [
      {
        "shot_id": "shot_01",
        "duration_sec": 5.0,
        "workflow_mode": "reference-to-video",
        "aspect_ratio": "16:9",
        "reference_assets": ["ref://char_alpha_v3.png", "ref://bg_office.png"],
        "subject_action": "Character walks through office door, looks at camera",
        "camera_move": "dolly-in",
        "audio_track_cue": "DIALOGUE: 'Welcome to the demo.'",
        "target_resolution": "1080p"
      },
      {
        "shot_id": "shot_02",
        "duration_sec": 7.0,
        "workflow_mode": "start-end-frame",
        "aspect_ratio": "16:9",
        "reference_assets": ["ref://char_alpha_v3.png"],
        "start_keyframe": "data:image/png;base64,iVBOR...",
        "end_keyframe": "data:image/png;base64,iVBOR...",
        "subject_action": "Character gestures toward product mockup on table",
        "camera_move": "pan-right",
        "audio_track_cue": "FOLEY: product placement thud",
        "target_resolution": "2K"
      },
      {
        "shot_id": "shot_03",
        "duration_sec": 5.0,
        "workflow_mode": "reference-to-video",
        "aspect_ratio": "16:9",
        "reference_assets": ["ref://char_alpha_v3.png", "ref://product_closeup.png"],
        "subject_action": "Character holds product, smiles",
        "camera_move": "push-in",
        "audio_track_cue": "DIALOGUE: 'This is the result.'",
        "target_resolution": "1080p"
      }
    ]
  }
}
```

## Mapping Schema Modes to Browser Workflows

### Reference-to-Video Character Consistency

1. Navigate to the [Reference-to-Video](https://seedance30.com/video/reference-to-video) workflow.
2. Upload your character reference image (PNG or JPG) as the identity anchor.
3. Paste the `subject_action` string from your shot schema into the prompt field.
4. Select the `camera_move` from the camera verb dropdown.
5. Set `aspect_ratio` and `target_resolution` to match your schema.
6. For drafts, use Seedance Fast (10 cr flat, 5s or 10s, silent) or Seedance Quality (2 cr/sec) to validate motion and framing before final renders.
7. Final renders at 1080p–2K use Seedance 1.5 Pro (4 cr/sec, 20 cr for 5s with audio) or Wan 3.0 (3–12 cr/sec depending on resolution).

### Start-End Frame Keyframe Interpolation

1. Navigate to the [Start-End Frame](https://seedance30.com/video/start-end-frame) workflow.
2. Upload `start_keyframe` and `end_keyframe` images (base64 or file upload).
3. Set `duration_sec` to match your schema.
4. The model interpolates motion between the two keyframes, preserving character identity from the reference assets.
5. Draft at 3–4 credits/sec using Seedance 2.0 Mini (3 cr/sec, 480p–720p) or Wan 3.0 480p (3 cr/sec).
6. Credits freeze when queued and auto-refund if upstream generation fails—no charge for failed jobs.

## Model Routing Table by Shot Requirement

| Shot Requirement | Recommended Model | Credit Rate | Notes |
|------------------|-------------------|-------------|-------|
| Dialogue/character continuity | Seedance 3.0 / 1.5 Pro | 4 cr/sec (1080p with audio) | Best character lock, native lip-sync |
| Low-cost 480p–720p drafts | Wan 3.0 | 3 cr/sec (480p), 6 cr/sec (720p) | Up to 30s continuous, 10 reference images |
| Fixed 8s B-roll | Veo 3.1 / Lite | 40 cr flat (8s with audio) | Fixed duration, no variable length |
| 15–30s high-motion takes | Kling v3.0 Pro / Kling 4 | 10 base + 22 cr/sec (Pro) | Up to 30s continuous, native 4K on Kling 4 |
| Silent fast drafts | Seedance Fast | 10 cr flat (5s or 10s) | No audio, fastest turnaround |
| High-res 2K+ renders | Seedance 2.0 | 14 cr/sec (480p–4K) | 70 cr for 5s with audio |

## Frequently Asked Questions

**Q: How do I chain shots beyond 12 seconds?**
A: The schema supports individual shots up to 12s. For longer sequences, chain multiple shots in sequence using consistent `character_refs` and `lighting_lock` global settings. Kling 4 handles up to 30s continuous takes natively. For local rendering, ComfyUI + open-weight Wan models support arbitrary durations if you own a 24GB+ GPU and render high weekly volume.

**Q: Can I maintain aspect ratio consistency across 21:9, 9:16, and 16:9 in the same storyboard?**
A: Yes. Each shot specifies its own `aspect_ratio` field. The workspace renders each shot independently across all 6 supported ratios (16:9, 9:16, 4:3, 3:4, 21:9, 1:1). For clean NLE editing, export all shots in a sequence at matching `aspect_ratio` and `target_resolution` (1080p–2K MP4).

**Q: How do I test schemas with the 40 starter credits?**
A: The 40 free starter credits (365-day validity) cover: 4 Seedance Fast clips (10 cr flat each), 2 five-second Seedance 1.5 Pro clips with audio (20 cr each), 2 five-second Wan 3.0 480p clips (15 cr each), or 1 fixed 8-second Veo 3.1 clip (40 cr). Use Seedance Fast for quick schema validation, then upgrade to a subscription for full-resolution renders. Subscriptions start at $20/mo (900 cr, annual $192/yr at 20% off).

**Q: Does the UI support multi-language schema editing?**
A: Yes. The workspace UI supports 12 languages. Schema files (JSON/YAML) are language-agnostic—field names and values use English keywords. The `subject_action` and `audio_track_cue` strings can be in any language supported by the underlying models.
