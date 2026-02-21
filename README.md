# Autonomous Batch Image Cropper

A fully client-side web application that automatically detects the primary subject in your images using in-browser machine learning and intelligently crops each image to your chosen aspect ratio.

**No images are uploaded to any server.** All processing happens entirely within your browser using TensorFlow.js and the COCO-SSD object detection model.

---

## [>>> Use the Live App <<<](https://scuffedepoch.com/autonomous-crop/)

---

## What It Does

Drop one or many images into the app. The AI detects the most prominent object in each image (people, animals, vehicles, etc.) and automatically centres the crop around it. When no object is detected, it falls back to a centre crop. Download your results individually or as a batch ZIP.

Built for designers, marketers, and content creators who need to batch-prepare images for platforms like Instagram (1:1), YouTube thumbnails (16:9), or print (4:3) without manual cropping.

## Features

- **Batch upload** -- drag-and-drop or file picker, accepts JPEG, PNG, WebP, and GIF
- **AI object detection** -- COCO-SSD model identifies up to 20 objects per image; highest-confidence detection anchors the crop
- **Aspect ratio presets** -- 1:1, 4:3, 16:9, 9:16, or enter a custom ratio
- **Crop preview grid** -- every image shows a thumbnail with a visible overlay of exactly what will be cropped
- **Manual override** -- click the edit button on any card to drag and resize the crop region yourself
- **Batch ZIP download** -- download all cropped images at once, or grab individual files
- **Confidence threshold** -- slider to control how strict detection is (0.1 to 0.9)
- **Class filter** -- restrict detection to specific COCO classes (e.g. "person", "cat")
- **Fallback control** -- choose between centre crop or skip when no object is found
- **Fully private** -- zero server uploads, everything runs in your browser

## How to Use

1. Open the app in your browser
2. Wait for the AI model to load (status shown in the header, takes a few seconds)
3. Drag and drop your images onto the drop zone, or click **Browse Files**
4. Select your desired aspect ratio from the presets or enter a custom ratio
5. Adjust the confidence threshold and class filter if needed
6. Click **Detect & Crop All**
7. Review the results in the preview grid -- edit any crop manually if needed
8. Click **Download All ZIP** or download individual images

## Self-Hosting

No build step required. Clone the repo and serve the files with any static web server:

```bash
git clone https://github.com/MushroomFleet/djz-autonomous-crop.git
cd djz-autonomous-crop
# Use any static server, for example:
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser. All dependencies (TensorFlow.js, COCO-SSD, JSZip) are loaded from CDN.

### Files

| File | Purpose |
|---|---|
| `index.html` | Main HTML structure, CDN dependencies, UI layout |
| `style.css` | Dark theme styles, responsive grid, modals |
| `app.js` | Application logic: model loading, uploads, batch processing, downloads |
| `crop-engine.js` | Bounding box to crop rectangle algorithm, canvas rendering |
| `manual-editor.js` | Draggable/resizable crop editor modal |

## Browser Requirements

- Modern browser with JavaScript enabled (Chrome, Firefox, Edge, Safari)
- WebGL support recommended for fast AI inference (falls back to CPU automatically with a warning)

## Citation

### Academic Citation

If you use this codebase in your research or project, please cite:

```bibtex
@software{djz_autonomous_crop,
  title = {Autonomous Batch Image Cropper: AI-powered client-side batch image cropping},
  author = {Drift Johnson},
  year = {2025},
  url = {https://github.com/MushroomFleet/djz-autonomous-crop},
  version = {1.0.0}
}
```

### Donate:

[![Ko-Fi](https://cdn.ko-fi.com/cdn/kofi3.png?v=3)](https://ko-fi.com/driftjohnson)
