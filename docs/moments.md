# How Clipy Local Picks Moments

When you record your screen with **Clipy Local**, it automatically picks out the most important moments from your recording and attaches a video frame to each one. It combines two sources of evidence:

1. **What your hands do on screen** (holding Control, drawing with the pen, clicking, and resting your pointer).
2. **What you say out loud** (when a speech/language model is enabled to detect spoken cues).

Every coordinate is saved in normalized `0..1` capture space (`x`, `y`), and every moment records `frame_at_ms`—the exact instant in the video that matches those coordinates.

---

## 1. Gesture & Input Rules (Always Active)

Clipy Local reads your interaction track and groups raw mouse and keyboard events into higher-level actions using fixed thresholds:

### Hold-Control Highlights (Flares)
* **How it works:** Holding down the **Control** key (without pressing another non-modifier key as a shortcut) highlights your cursor spot on screen.
* **Thresholds:**
  * **120 ms grace window (`FLARE_GRACE_MS = 120`):** Taps shorter than `120 ms` are ignored so accidental key presses do not trigger a highlight.
  * **400 ms standalone minimum (`STANDALONE_FLARE_MIN_MS = 400`):** If you do not pair a highlight with a spoken cue, it must last at least `400 ms` (`0.4 s`) to become a standalone moment.
  * **Frame timing (`FLARE_TRAIL_LEAD_MS = 120`):** The snapshot frame is captured `120 ms` before you release Control so the highlight ring is still visible on screen.

### Pen Strokes (Drawings)
* **How it works:** When you toggle on the annotation overlay and draw by hand with the primary mouse button, Clipy Local records each stroke's normalized path.
* **Thresholds:**
  * **2,500 ms grouping gap (`DRAW_CLUSTER_GAP_MS = 2500`):** Separate pen strokes drawn within `2.5 s` of each other are merged into a single drawing moment, anchored at the center of their bounding box.
  * **Frame timing:** The frame is taken at the end of the drawing (`end_ms`) when the full annotation is visible.
  * **Safety cap (`ANNOTATION_MOMENTS_CEILING = 200`):** At most `200` combined flare and drawing moments are kept per recording.

### Click Clusters
* **How it works:** Rapid or repeated clicks in the same spot (such as double-clicking or clicking through a small control) are grouped into one click cluster instead of flooding your summary with duplicate moments.
* **Thresholds:**
  * **1,500 ms gap (`CLICK_CLUSTER_GAP_MS = 1500`):** Clicks occurring within `1.5 s` of the previous click in the cluster stay grouped together.
  * **28 px radius (`CLICK_CLUSTER_RADIUS_PX = 28`):** Clicks must stay within `28 pixels` of the cluster's starting position (and share the same UI element label, if captured).
  * **Standalone limit (`MAX_STANDALONE_CLICKS = 8`):** When not paired with a spoken cue, Clipy Local keeps up to `8` standalone click clusters, prioritizing clusters with higher click counts.

### Pointer Rests (Hovers)
* **How it works:** Pausing your mouse over an area signals visual attention—like pointing at a chart, menu, or line of code while explaining it.
* **Thresholds:**
  * **28 px radius (`HOVER_RADIUS_PX = 28`):** Your pointer must stay within a `28-pixel` circle to count as resting.
  * **900 ms minimum rest (`HOVER_MIN_MS = 900`):** A pause lasting at least `900 ms` (`0.9 s`) is recorded as a hover dwell and can attach to a nearby spoken cue.
  * **2,000 ms standalone rest (`STANDALONE_HOVER_MIN_MS = 2000`):** If there is no spoken cue nearby, a pointer rest on its own must last at least `2,000 ms` (`2.0 s`) to become a standalone moment.
  * **Standalone limit (`MAX_STANDALONE_HOVERS = 6`):** Clipy Local keeps up to `6` standalone pointer rests, ranked by longest duration.

---

## 2. What a Model Adds with Spoken Cues

When a speech/language model is configured, Clipy Local transcribes your narration and sends a compacted summary of your cursor activity (`clicks`, `hovers`, `flares`, `drawings`, `scrolls`, and `key_bursts`) to the model.

1. **Spoken Cues (`deixis`):** The model identifies moments where your voice calls attention to something on screen (for example, *"notice this error here"* or *"click Save to apply"*).
2. **Fusing Speech with Hand Actions:** Each spoken cue looks for matching hand evidence within **`3,000 ms` before (`FUSE_BEFORE_MS = 3000`)** to **`5,000 ms` after (`FUSE_AFTER_MS = 5000`)** the cue:
   * **Click match (`fused`):** Pairs the cue with the closest click cluster (preferring clicks at or shortly after the cue) and appends the clicked UI label when available.
   * **Highlight or drawing match (`flare` / `draw`):** Anchors the spoken cue to a nearby Control-hold highlight or pen drawing.
   * **Pointer rest match (`hover`):** Anchors the cue to a nearby `>= 900 ms` hover dwell—or, if no dwell exists, to a parked cursor sample within `600 ms` (`FALLBACK_MAX_SAMPLE_GAP_MS = 600`) as long as the pointer is moving slower than `180 px/s` (`MID_FLIGHT_MAX_SPEED_PX_S = 180`).
   * **Speech-only cue (`deixis`):** If the cursor was in mid-flight or off-screen, Clipy Local still keeps the spoken moment without coordinates.
3. **Deduplicating Leftover Actions:** Any flare, drawing, click cluster, or `>= 2,000 ms` pointer rest not already claimed by a spoken cue—and not within `2,000 ms` (`INTERACTION_DEDUPE_MS = 2000`) of an existing moment—is added as a standalone moment, enriched with whatever you were saying within `8,000 ms` (`8 s`) of that timestamp.

---

## 3. Summary of Thresholds

| Rule | Constant | Value | Meaning |
| :--- | :--- | :--- | :--- |
| Click grouping time | `CLICK_CLUSTER_GAP_MS` | `1500` ms | Max gap between clicks in one cluster |
| Click grouping distance | `CLICK_CLUSTER_RADIUS_PX` | `28` px | Max distance from the first click in a cluster |
| Pointer rest radius | `HOVER_RADIUS_PX` | `28` px | Max pointer movement during a rest |
| Pointer rest (with cue) | `HOVER_MIN_MS` | `900` ms | Minimum rest to pair with a spoken cue |
| Pointer rest (alone) | `STANDALONE_HOVER_MIN_MS` | `2000` ms | Minimum rest to become a standalone moment |
| Control-hold grace | `FLARE_GRACE_MS` | `120` ms | Minimum hold before a flare starts |
| Control-hold (alone) | `STANDALONE_FLARE_MIN_MS` | `400` ms | Minimum duration for a standalone flare |
| Flare frame lead | `FLARE_TRAIL_LEAD_MS` | `120` ms | Capture frame before Control release |
| Pen stroke grouping | `DRAW_CLUSTER_GAP_MS` | `2500` ms | Max gap between strokes in one drawing |
| Cue fusion window | `FUSE_BEFORE_MS` / `FUSE_AFTER_MS` | `3000` / `5000` ms | Window around a spoken cue to match actions |
| Parked cursor speed | `MID_FLIGHT_MAX_SPEED_PX_S` | `180` px/s | Max cursor speed for fallback cue anchoring |
| Interaction dedupe | `INTERACTION_DEDUPE_MS` | `2000` ms | Minimum spacing from already-covered moments |

---

## 4. Example AREC Moment & Frame

In an `.arec` recording bundle, each picked moment links its timestamp (`t_ms`), normalized coordinates (`x`, `y`), and extracted video frame (`frame_at_ms`):

```json
{
  "moments": [
    {
      "t_ms": 14200,
      "source": "fused",
      "caption": "Opens the export settings panel, clicked 'Export'",
      "x": 0.8425,
      "y": 0.115,
      "frame_at_ms": 14650,
      "frame": "frames/moment-001.jpg"
    }
  ]
}
```

In this example, the speaker mentions export settings at `14.2 s` (`t_ms: 14200`) and clicks **Export** `450 ms` later (`14650 ms`). Because `450 ms` falls within the `5,000 ms` post-cue window, Clipy Local fuses them into a single `fused` moment and extracts the frame at `frame_at_ms: 14650` where the click occurred.
