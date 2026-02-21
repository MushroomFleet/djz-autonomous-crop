# Autonomous Batch Image Cropper

<!-- TINS Specification v1.0 -->
<!-- ZS:COMPLEXITY:MEDIUM -->
<!-- ZS:PRIORITY:HIGH -->
<!-- ZS:PLATFORM:WEB -->
<!-- ZS:LANGUAGE:JAVASCRIPT -->

---

## Description

Autonomous Batch Image Cropper is a fully client-side HTML5 web application that accepts one or many images, automatically detects the primary subject using in-browser machine learning (TensorFlow.js COCO-SSD), and intelligently crops each image to a user-selected aspect ratio — defaulting to 1:1 (square). No images are uploaded to any server; all processing occurs entirely within the browser via the Canvas API and WebGL-accelerated inference.

The target audience is designers, marketers, and content creators who need to batch-prepare images for platforms like Instagram (1:1), YouTube thumbnails (16:9), or print (4:3) without manual cropping. The system removes human effort by using bounding box data from object detection to centre-crop around the most prominent detected subject. When no object is detected, the system falls back to a centre-crop strategy.

---

## Functionality

### Core Features

1. **Batch image upload** — drag-and-drop zone or file picker accepting multiple images (JPEG, PNG, WebP, GIF). No file size limit enforced by the app (browser memory permitting).
2. **Autonomous object detection** — TensorFlow.js COCO-SSD model runs in-browser to identify bounding boxes of up to 20 objects per image; the highest-confidence detection is used to anchor the crop.
3. **Aspect ratio selection** — user picks from predefined ratios or enters a custom ratio before or after upload.
4. **Crop preview grid** — each uploaded image shows a thumbnail with a visible crop overlay (coloured border/overlay rectangle) showing exactly what will be cropped.
5. **Individual override** — user can click any preview card to manually drag the crop region before final download.
6. **Batch download** — downloads all cropped images as a ZIP file using JSZip; individual downloads also available per card.
7. **Processing status** — per-image status badge: `Queued → Detecting → Cropping → Ready → Error`.
8. **Confidence threshold control** — slider (0.1–0.9, default 0.5) that sets `minScore` passed to COCO-SSD; lower = more detections, higher = stricter.
9. **Detection class filter** — optional free-text field to restrict which COCO classes count (e.g. "person", "cat"). Leave blank to use any class.
10. **Fallback strategy toggle** — if detection fails or no object found, user chooses between: `Centre crop` (default) or `Skip image`.

---

### UI Layout (ASCII)

```
+============================================================+
|  📷 Autonomous Batch Cropper                    [?] Help  |
+============================================================+
|  ┌─────────────────────────────────────────────────────┐  |
|  │  Drag & drop images here, or  [Browse Files]        │  |
|  │  Supports: JPG, PNG, WebP, GIF  (batch OK)          │  |
|  └─────────────────────────────────────────────────────┘  |
|                                                            |
|  Aspect Ratio: [1:1 ▼]   [1:1][4:3][16:9][9:16][Custom]  |
|  Custom: W [__] : H [__]                                   |
|                                                            |
|  Min Confidence: ●──────────── 0.50                        |
|  Class Filter: [____________] (blank = any)                |
|  Fallback:  ● Centre Crop   ○ Skip Image                  |
|                                                            |
|  [🔍 Detect & Crop All]     [⬇ Download All ZIP]          |
+------------------------------------------------------------+
|  PREVIEW GRID (3-col, responsive)                          |
|  ┌────────────┐  ┌────────────┐  ┌────────────┐           |
|  │ [image]    │  │ [image]    │  │ [image]    │           |
|  │ ╔══════╗   │  │ ╔══════╗   │  │  (detect.  │           |
|  │ ║ crop ║   │  ║ ║ crop ║   │  │   failed)  │           |
|  │ ╚══════╝   │  │ ╚══════╝   │  │            │           |
|  │ 🟢 Ready   │  │ 🟡 Detect… │  │ 🔴 Error   │           |
|  │ cat 0.87   │  │            │  │            │           |
|  │ [👁][⬇][✏]│  │ [👁][⬇][✏]│  │ [👁][⬇][✏]│           |
|  └────────────┘  └────────────┘  └────────────┘           |
+============================================================+
```

**Icon key:** 👁 = full preview, ⬇ = download this image, ✏ = manual crop editor

---

### User Flows

#### Flow A — Happy Path (auto crop)
1. User opens app; model loads in background (spinner on the header icon, disappears when ready).
2. User drag-drops 5 images onto the drop zone.
3. Cards appear immediately with status `Queued`.
4. User selects `16:9` ratio and leaves confidence at 0.5.
5. User clicks **Detect & Crop All**.
6. Cards cycle through `Detecting → Cropping → Ready` sequentially (one at a time, to avoid memory spikes).
7. Each card shows a green overlay representing the crop region centred on the primary detected object.
8. User clicks **Download All ZIP**; a file `crops_16x9.zip` is downloaded containing all 5 cropped images at native resolution.

#### Flow B — Manual Override
1. After auto-detection, user clicks ✏ on a card where the crop looks wrong.
2. A modal opens showing the full image with a draggable/resizable crop rectangle locked to the chosen aspect ratio.
3. User repositions the rectangle and clicks **Apply**.
4. Card updates with the new crop preview and status returns to `Ready`.

#### Flow C — Detection Fallback
1. Image is a flat-colour graphic with no COCO-recognisable objects.
2. After detection, status shows `🟡 No object found — centre cropped`.
3. If fallback is `Skip Image`, status shows `🔴 Skipped` and image is excluded from ZIP.

#### Flow D — Error State
1. An image file is corrupted or unsupported.
2. Card immediately shows `🔴 Error: Could not load image` with a retry button.
3. Retry reloads the file from the in-memory `File` object and re-queues it.

---

### Edge Cases

- **Very tall or very wide images** — bounding box + aspect ratio may clip the subject; padding is added (up to 10% of the smaller dimension) before cropping to keep the subject fully visible.
- **Multiple high-confidence objects** — the system picks the detection with the highest `score`. Tied scores use the largest bbox area.
- **Object bbox exceeds target aspect ratio bounds** — the crop window expands to include the full bbox, then re-centred; it never clips a detected object's bbox.
- **Image smaller than crop output** — crop is performed at native resolution; no upscaling is applied. A warning badge reads `⚠ Small source`.
- **Model not yet loaded** — the **Detect & Crop All** button is disabled with tooltip `"Loading AI model…"` until `cocoSsd.load()` resolves.
- **Zero images uploaded** — **Detect & Crop All** and **Download All** buttons remain disabled.
- **Custom ratio with W=0 or H=0** — validated before enabling the ratio; shows inline error `"Ratio values must be positive integers"`.
- **Browser without WebGL** — TensorFlow.js falls back to CPU backend automatically. A yellow banner warns `"WebGL not available — processing may be slow"`.

---

## Technical Implementation

### Architecture

Pure client-side single-page application. No backend, no server uploads. Three logical layers:

```
┌─────────────────────────────────────────────────┐
│  UI Layer (HTML5 + CSS3 + Vanilla JS)           │
│  Drop zone, preview grid, controls, modals      │
├─────────────────────────────────────────────────┤
│  Detection Layer (TensorFlow.js + COCO-SSD)     │
│  Model loading, inference, bbox extraction      │
├─────────────────────────────────────────────────┤
│  Crop Layer (Canvas API)                        │
│  Crop math, aspect ratio enforcement, export    │
└─────────────────────────────────────────────────┘
```

**Files produced by an LLM implementing this spec:**

```
index.html          ← single HTML file (all CSS and JS inline or in same dir)
style.css           ← application styles
app.js              ← main application logic
crop-engine.js      ← bounding box → crop rect algorithm
manual-editor.js    ← drag-resize crop modal
```

All files may be inlined into a single `index.html` if preferred for portability.

---

### Dependencies (CDN)

```html
<!-- TensorFlow.js core (WebGL backend) -->
<script src="https://cdn.jsdelivr.net/npm/@tensorflow/tfjs@4.x/dist/tf.min.js"></script>

<!-- COCO-SSD object detection model -->
<script src="https://cdn.jsdelivr.net/npm/@tensorflow-models/coco-ssd@2.x/dist/coco-ssd.min.js"></script>

<!-- JSZip for batch ZIP download -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/jszip/3.10.1/jszip.min.js"></script>

<!-- FileSaver.js for triggering download -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/FileSaver.js/2.0.5/FileSaver.min.js"></script>
```

No build step required. All dependencies loaded from CDN.

---

### Data Models

#### ImageItem (one per uploaded file)

```javascript
{
  id: string,                    // UUID generated on upload
  file: File,                    // Original File object from input
  originalImage: HTMLImageElement, // Loaded DOM image element
  naturalWidth: number,          // px
  naturalHeight: number,         // px
  detections: Detection[],       // Raw COCO-SSD output
  primaryDetection: Detection | null, // Highest score detection (or null)
  cropRect: CropRect,            // Final crop rectangle (auto or manual)
  croppedCanvas: HTMLCanvasElement | null, // Result canvas
  status: "queued" | "detecting" | "cropping" | "ready" | "error" | "skipped",
  errorMessage: string | null,
  isManualOverride: boolean,     // True if user moved crop rect
  warningMessage: string | null  // e.g. "Small source"
}
```

#### Detection (from COCO-SSD)

```javascript
{
  bbox: [x, y, width, height],   // pixels, relative to displayed image
  class: string,                 // COCO class label e.g. "person"
  score: number                  // 0.0–1.0 confidence
}
```

#### CropRect

```javascript
{
  x: number,       // px, top-left corner on source image
  y: number,       // px, top-left corner on source image
  width: number,   // px, width of crop on source image
  height: number   // px, height of crop on source image
}
```

#### AppSettings

```javascript
{
  aspectRatio: { w: number, h: number },  // default { w: 1, h: 1 }
  minScore: number,                       // 0.1–0.9, default 0.5
  classFilter: string[],                  // [] means any class
  fallbackStrategy: "centre" | "skip",    // default "centre"
  outputFormat: "image/jpeg" | "image/png", // default "image/jpeg"
  outputQuality: number                   // 0.0–1.0, default 0.9 (JPEG only)
}
```

---

### Key Algorithms

#### 1. Model Loading

```javascript
// app.js
let cocoModel = null;

async function loadModel() {
  updateModelStatus('loading');
  try {
    cocoModel = await cocoSsd.load({ base: 'lite_mobilenet_v2' });
    updateModelStatus('ready');
  } catch (err) {
    updateModelStatus('error');
    showBanner('Could not load detection model. Check your network.', 'error');
  }
}

loadModel(); // called on DOMContentLoaded
```

#### 2. Object Detection per Image

```javascript
// app.js
async function detectObjects(imageItem, settings) {
  imageItem.status = 'detecting';
  renderCard(imageItem);

  const predictions = await cocoModel.detect(
    imageItem.originalImage,
    20,               // maxNumBoxes
    settings.minScore
  );

  // Apply class filter if set
  const filtered = settings.classFilter.length > 0
    ? predictions.filter(p => settings.classFilter.includes(p.class))
    : predictions;

  // Sort by score desc, area desc on tie
  filtered.sort((a, b) => {
    if (b.score !== a.score) return b.score - a.score;
    return (b.bbox[2] * b.bbox[3]) - (a.bbox[2] * a.bbox[3]);
  });

  imageItem.detections = filtered;
  imageItem.primaryDetection = filtered[0] || null;
}
```

#### 3. Bounding Box → Crop Rectangle

```javascript
// crop-engine.js
function computeCropRect(imageItem, settings) {
  const { naturalWidth: W, naturalHeight: H } = imageItem;
  const { w: rw, h: rh } = settings.aspectRatio;
  const targetRatio = rw / rh;

  let anchorX, anchorY, anchorW, anchorH;

  if (imageItem.primaryDetection) {
    [anchorX, anchorY, anchorW, anchorH] = imageItem.primaryDetection.bbox;
    // Add 10% padding around bbox, clamped to image bounds
    const padX = anchorW * 0.10;
    const padY = anchorH * 0.10;
    anchorX = Math.max(0, anchorX - padX);
    anchorY = Math.max(0, anchorY - padY);
    anchorW = Math.min(W - anchorX, anchorW + padX * 2);
    anchorH = Math.min(H - anchorY, anchorH + padY * 2);
  } else {
    // Centre crop fallback: anchor is the entire image
    anchorX = 0; anchorY = 0; anchorW = W; anchorH = H;
  }

  // Centre of the anchor region
  const cx = anchorX + anchorW / 2;
  const cy = anchorY + anchorH / 2;

  // Compute crop dimensions that contain the anchor and match target ratio
  let cropW, cropH;
  const anchorRatio = anchorW / anchorH;

  if (anchorRatio > targetRatio) {
    // Anchor is wider than target ratio → match width
    cropW = anchorW;
    cropH = cropW / targetRatio;
  } else {
    // Anchor is taller than target ratio → match height
    cropH = anchorH;
    cropW = cropH * targetRatio;
  }

  // Clamp to image bounds
  cropW = Math.min(cropW, W);
  cropH = Math.min(cropH, H);

  // Centre crop around cx, cy and clamp position
  let cropX = cx - cropW / 2;
  let cropY = cy - cropH / 2;
  cropX = Math.max(0, Math.min(cropX, W - cropW));
  cropY = Math.max(0, Math.min(cropY, H - cropH));

  return { x: Math.round(cropX), y: Math.round(cropY),
           width: Math.round(cropW), height: Math.round(cropH) };
}
```

#### 4. Applying the Crop via Canvas

```javascript
// crop-engine.js
function applyCrop(imageItem, cropRect, settings) {
  imageItem.status = 'cropping';
  const canvas = document.createElement('canvas');

  // Output canvas size = crop rect size (native resolution)
  canvas.width = cropRect.width;
  canvas.height = cropRect.height;

  const ctx = canvas.getContext('2d');
  ctx.drawImage(
    imageItem.originalImage,
    cropRect.x, cropRect.y, cropRect.width, cropRect.height, // source
    0, 0, cropRect.width, cropRect.height                    // destination
  );

  imageItem.croppedCanvas = canvas;
  imageItem.cropRect = cropRect;
  imageItem.status = 'ready';

  if (cropRect.width < 200 || cropRect.height < 200) {
    imageItem.warningMessage = 'Small source';
  }
}
```

#### 5. Batch Processing Queue

```javascript
// app.js — process one at a time to manage memory
async function processAll(imageItems, settings) {
  for (const item of imageItems) {
    if (item.status === 'error') continue;
    try {
      await detectObjects(item, settings);

      if (!item.primaryDetection && settings.fallbackStrategy === 'skip') {
        item.status = 'skipped';
        renderCard(item);
        continue;
      }

      const cropRect = computeCropRect(item, settings);
      applyCrop(item, cropRect, settings);
    } catch (err) {
      item.status = 'error';
      item.errorMessage = err.message;
    }
    renderCard(item);
    // Yield to UI thread between images
    await new Promise(r => setTimeout(r, 0));
  }
}
```

#### 6. Batch ZIP Download

```javascript
// app.js
async function downloadAllZip(imageItems, settings) {
  const zip = new JSZip();
  const ratio = `${settings.aspectRatio.w}x${settings.aspectRatio.h}`;
  const ext = settings.outputFormat === 'image/jpeg' ? 'jpg' : 'png';

  for (const item of imageItems) {
    if (item.status !== 'ready') continue;

    const blob = await new Promise(resolve =>
      item.croppedCanvas.toBlob(resolve, settings.outputFormat, settings.outputQuality)
    );
    const safeName = item.file.name.replace(/\.[^.]+$/, '');
    zip.file(`${safeName}_${ratio}.${ext}`, blob);
  }

  const content = await zip.generateAsync({ type: 'blob' });
  saveAs(content, `crops_${ratio}.zip`);
}
```

#### 7. Manual Crop Editor Modal

```javascript
// manual-editor.js
// Opens a modal with the full image drawn on a canvas.
// Overlays a resizable/draggable rectangle locked to the target aspect ratio.
// Exposes openEditor(imageItem, settings, onApply) function.
// On Apply: calls onApply(newCropRect) and closes modal.
// Rectangle is drawn using canvas 2D API with a semi-transparent mask outside the crop zone.
// Mouse events (mousedown, mousemove, mouseup) handle drag (move) and corner-drag (resize).
// Touch events (touchstart, touchmove, touchend) mirror mouse events for mobile support.
// Resize handles are 12×12px squares at each corner, highlighted on hover.
// Aspect ratio lock: when resizing, height = width / targetRatio (always).
```

---

### Crop Preview Overlay (Card Rendering)

Each card in the preview grid renders as follows:

1. Draw the original image as a thumbnail (max 240×240px, maintaining aspect ratio).
2. Compute the scale factor: `scale = thumbnailWidth / naturalWidth`.
3. Draw the crop rectangle at `{ x * scale, y * scale, width * scale, height * scale }` as a semi-transparent coloured overlay (rgba(99, 179, 237, 0.35)) with a solid 2px border (#63B3ED).
4. Show status badge below the thumbnail.
5. Show class label and score if detection succeeded (e.g. `cat 0.87`).

---

### Style Guide

| Token | Value |
|---|---|
| Background | #0F172A (dark navy) |
| Surface | #1E293B |
| Card bg | #263548 |
| Accent | #63B3ED (blue) |
| Success | #48BB78 (green) |
| Warning | #F6AD55 (amber) |
| Error | #FC8181 (red) |
| Text primary | #F1F5F9 |
| Text muted | #94A3B8 |
| Font | system-ui, sans-serif |
| Border radius | 8px (cards), 4px (buttons) |
| Drop zone border | 2px dashed #63B3ED, dashed-anim on hover |

Drop zone drag-over state: border becomes solid, background tints to rgba(99,179,237,0.08).

Buttons use accent background with white text. Disabled state: opacity 0.4, cursor not-allowed.

---

## Accessibility Requirements

- All interactive elements are keyboard focusable (Tab order follows visual order).
- Drop zone has `role="button"` and `aria-label="Image drop zone. Press Enter or Space to open file picker."`.
- Status badges use `aria-live="polite"` region so screen readers announce status changes.
- Colour is never the sole indicator of state (badges include text labels).
- Modal trap focus within it while open; Escape closes the modal.
- Canvas crop previews have `aria-label="Crop preview for [filename]"` on the wrapping element.

---

## Performance Goals

- Model load time: < 3 seconds on a 10 Mbps connection (lite_mobilenet_v2 is ~3 MB).
- Detection per image: < 500 ms on a mid-range laptop (WebGL backend).
- Crop rendering (Canvas): < 50 ms per image at any resolution.
- Batch of 20 images: fully processed within 15 seconds on a mid-range device.
- Memory: dispose TensorFlow tensors after each inference to prevent WebGL memory leak (`tf.dispose` or use `tf.tidy`).

```javascript
// Wrap detection in tf.tidy to auto-dispose intermediate tensors
const predictions = await tf.tidy(() => cocoModel.detect(img, 20, minScore));
```

---

## Testing Scenarios

| Scenario | Expected Result |
|---|---|
| Upload 1 JPEG with a person | Detects "person", crops tightly around person, status=Ready |
| Upload 1 image with no COCO objects | Falls back to centre crop, status shows warning |
| Upload 20 images at once | All process sequentially, no browser crash |
| Set class filter to "cat", upload image with dog | No detection match, fallback applied |
| Upload corrupted PNG | Status = Error with message |
| Click ✏ on Ready card | Manual editor opens with correct crop rect |
| Move crop rect in editor, Apply | Card updates, isManualOverride = true |
| Click Download All ZIP | ZIP contains only Ready images in correct ratio |
| Resize browser window | Preview grid reflows, overlays remain accurate |
| No WebGL available | CPU fallback activates, yellow banner shown |

---

## Extended Features (Optional Enhancements)

- **Face detection mode** — use `@tensorflow-models/face-detection` as an alternative anchor source for portraits.
- **Smart padding options** — choose between `contain` (always show full subject) or `fill` (crop tight to bbox).
- **Output resolution control** — user sets maximum output pixel width (e.g. 1080px); canvas scales accordingly.
- **Per-image ratio override** — right-click a card to assign a different ratio from the global setting.
- **Undo/Redo** — Ctrl+Z restores previous crop rect for the last edited card.
- **EXIF preservation** — use `piexifjs` to strip/preserve EXIF orientation data in output JPEGs.
- **Progress bar** — global progress bar showing `X of N images processed` during batch run.
