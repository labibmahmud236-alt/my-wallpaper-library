# 🖼️ Wallpaper Library

A curated, fully optimized collection of **38 high-resolution mobile wallpapers**
across **13 categories**, served as fast-loading WebP with jsDelivr CDN delivery.

Every wallpaper ships in two versions:

| Variant | Size | Quality | Purpose |
|---------|------|---------|---------|
| Full | Original resolution | WebP q88 | Device wallpaper |
| Thumbnail | 320 px wide | WebP q78 | Fast gallery grids |

## 📊 Library Info

- **Total wallpapers:** 38
- **Total categories:** 13
- **Image format:** WebP (full + thumbnail)
- **Last updated:** 2026-12-20T19:07:55Z
- **License:** free for personal use

### Categories

| Category | ID | Count |
|----------|----|-------|
| Abstract | `abstract` | 6 |
| Nature | `nature` | 6 |
| Art | `art` | 5 |
| Photography | `photography` | 4 |
| Anime | `anime` | 3 |
| Dark | `dark` | 3 |
| Animals | `animals` | 2 |
| Minimal | `minimal` | 2 |
| Mountains | `mountains` | 2 |
| Space | `space` | 2 |
| City | `city` | 1 |
| Gaming | `gaming` | 1 |
| Landscape | `landscape` | 1 |

## 📁 Repository Structure

```
wallpaper-library/
├── wallpapers.json              # library metadata + image URLs
├── README.md
├── wallpapers/
│   ├── full/                    # full-resolution WebP wallpapers
│   └── thumbnails/              # 320px WebP thumbnails
└── reports/
    └── processing-summary.json  # build / processing report
```

Full and thumbnail files share the same base name, e.g.
`wallpapers/full/nature_001.webp` ↔ `wallpapers/thumbnails/nature_001.webp`.

## 🔗 URLs

- **Metadata JSON:** https://cdn.jsdelivr.net/gh/labibmahmud236-alt/my-wallpaper-library@main/wallpapers.json
- **CDN base:** https://cdn.jsdelivr.net/gh/labibmahmud236-alt/my-wallpaper-library@main
- **Full image pattern:** `https://cdn.jsdelivr.net/gh/labibmahmud236-alt/my-wallpaper-library@main/wallpapers/full/{id}.webp`
- **Thumbnail pattern:** `https://cdn.jsdelivr.net/gh/labibmahmud236-alt/my-wallpaper-library@main/wallpapers/thumbnails/{id}.webp`
- **GitHub:** https://github.com/labibmahmud236-alt/my-wallpaper-library

## 🧩 JSON Schema

```json
{
  "version": 1,
  "lastUpdated": "ISO-8601 timestamp",
  "totalWallpapers": 0,
  "categories": [{ "id": "nature", "name": "Nature", "count": 0 }],
  "wallpapers": [
    {
      "id": "nature_001",
      "name": "Display name",
      "category": "nature",
      "thumbnail": "absolute CDN url",
      "image": "absolute CDN url",
      "width": 1440,
      "height": 3200,
      "format": "webp"
    }
  ]
}
```

### Example entry

```json
{
  "id": "abstract_001",
  "name": "Copper Curves",
  "category": "abstract",
  "thumbnail": "https://cdn.jsdelivr.net/gh/labibmahmud236-alt/my-wallpaper-library@main/wallpapers/thumbnails/abstract_001.webp",
  "image": "https://cdn.jsdelivr.net/gh/labibmahmud236-alt/my-wallpaper-library@main/wallpapers/full/abstract_001.webp",
  "width": 640,
  "height": 1390,
  "format": "webp"
}
```

## 🚀 Integration

### JavaScript / TypeScript

```js
const LIBRARY_URL = "https://cdn.jsdelivr.net/gh/labibmahmud236-alt/my-wallpaper-library@main/wallpapers.json";

async function loadWallpapers() {
  const res = await fetch(LIBRARY_URL);
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json();
}

// Render a gallery
loadWallpapers().then(({ wallpapers }) => {
  document.querySelector("#gallery").innerHTML = wallpapers
    .map(w => `<img src="${w.thumbnail}" alt="${w.name}" loading="lazy">`)
    .join("");
});
```

### Filter by category

```js
const onlyNature = wallpapers.filter(w => w.category === "nature");
```

### Android (Kotlin) — download a wallpaper

```kotlin
val wallpaper = wallpapers.first()
val bitmap = BitmapFactory.decodeStream(URL(wallpaper.image).openStream())
```

## 🖼️ Image Notes

- All images are WebP (lossy, high quality) and validated after encoding.
- Original aspect ratio and composition are preserved — no stretching, no cropping.
- EXIF orientation is applied; transparency is preserved where present.
- Thumbnails are Lanczos-resized to 320 px width with automatic height.

## ➕ Adding Wallpapers

Drop new images into the source folder and re-run the build pipeline. Files are
content-hashed, so already-published wallpapers keep their IDs and are not
re-uploaded; only new images are processed, named, categorized and pushed.

## 📄 Processing Report

Machine-readable build details: [`reports/processing-summary.json`](reports/processing-summary.json)
