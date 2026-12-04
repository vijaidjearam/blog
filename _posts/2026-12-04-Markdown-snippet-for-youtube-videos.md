---
date: 2026-12-04 12:25:00
title: MarkDown Snippet for Youtube videos
category: MarkDown
tags: markdown 
---

# Here is the pure Markdown version. It displays a YouTube video thumbnail with a clickable play preview.

### **Markdown snippet**

```
Video guide:

[![Watch on YouTube](https://img.youtube.com/vi/VIDEO_ID/0.jpg)](https://www.youtube.com/watch?v=VIDEO_ID)
```

### **Compact version (text and thumbnail on the same line)**

```
Video guide: [![Watch on YouTube](https://img.youtube.com/vi/VIDEO_ID/default.jpg)](https://www.youtube.com/watch?v=VIDEO_ID)
```

**Available YouTube thumbnail sizes:**

| URL suffix          | Resolution |
| ------------------- | ---------- |
| `default.jpg`       | 120 × 90   |
| `mqdefault.jpg`     | 320 × 180  |
| `hqdefault.jpg`     | 480 × 360  |
| `sddefault.jpg`     | 640 × 480  |
| `maxresdefault.jpg` | 1280 × 720 |

**My recommendation:** Use `mqdefault.jpg` for a compact preview in your Jekyll documentation.

Replace `VIDEO_ID` with the ID of your YouTube video.

## To make the tag and the image inline

Markdown images are inline by default, but the thumbnail is likely rendering on its own line (or with the text sitting at the bottom of it) because of how the renderer handles it. A few ways to get "Video guide:" sitting neatly beside the thumbnail:

**Option 1: HTML with vertical alignment (most reliable)**

```markdown
Video guide: <a href="https://www.youtube.com/watch?v=VIDEO_ID"><img src="https://img.youtube.com/vi/VIDEO_ID/default.jpg" alt="Watch on YouTube" height="90" align="middle"></a>
```

`align="middle"` centers the text vertically against the image instead of letting it sit on the baseline (which is what's happening in your screenshot).

**Option 2: Table layout (works on GitHub and most renderers)**

```markdown
| | |
|---|---|
| Video guide: | [![Watch on YouTube](https://img.youtube.com/vi/VIDEO_ID/default.jpg)](https://www.youtube.com/watch?v=VIDEO_ID) |
```

**Option 3: Smaller thumbnail so it flows with the text**

Keep your markdown, but use HTML to constrain the height:

```markdown
Video guide: [<img src="https://img.youtube.com/vi/VIDEO_ID/default.jpg" height="40">](https://www.youtube.com/watch?v=VIDEO_ID)
```

A few notes:

- `default.jpg` is only 120×90 px. If you want a sharper image, use `mqdefault.jpg` (320×180) and set a `height` or `width` to scale it down.
- Some renderers strip `align` or inline styles. If Option 1 doesn't work, try `style="vertical-align: middle"` instead of `align`.
- Make sure there's no blank line between "Video guide:" and the image, or it will become a separate paragraph.

