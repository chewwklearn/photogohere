# Photo Sorter

Sort a folder of photos and videos into tidy folders, right in your browser. It's one HTML file with nothing to install, and your photos are never uploaded.

**Use it online:** https://chewwklearn.github.io/photo-sorter/
**Or offline:** download [`PhotoSorter.html`](PhotoSorter.html) and open it in Chrome or Edge.

## How it works

1. Click **Choose folder…** and allow access to a folder of photos.
2. Your files land in **the pile**: a slowly turning heap in the middle.
3. Press **Space** to deal the pile onto the cards. Photos go by the date they were taken, and videos go to their year.
   Press **✨ Sort with AI** first if you'd like the photos filed by what's in them (People, Pets, Food, Nature, City, Documents, or your own categories).
4. Fix anything by hand: drag photos onto a card, or select them and press **1–9**, **D** (by date) or **X** (to delete).
5. Press **Copy N sorted files** to create the folders. Files are copied by default; switch to moving them under **Options**.

**Duplicates** (exact copies) and **screenshots** are found automatically and set aside in a `_Cleanup` folder. Nothing is ever deleted by the page.

## Keyboard

| Key | Does |
| --- | --- |
| Space | Sort the pile (press again to skip the animation) |
| 1–9 | Send selected photos to that category |
| D / X | Send to By date / To delete |
| 0 | Back to the pile (when viewing a card) |
| Enter or double-click | Preview |
| ← → ↑ ↓ | Move around, Shift to select |
| Ctrl+A / Esc | Select all / clear selection |

## Good to know

- **Browser:** needs **Chrome or Edge**. Other browsers don't let web pages write to folders.
- **The AI** is OpenAI's CLIP model running in your browser through [transformers.js](https://github.com/huggingface/transformers.js). The first use downloads about 150 MB.
- **Dates:** "date taken" is read from the photo's EXIF data. Photos without it (screenshots, PNGs, HEIC) use the file's date.
- **No preview** in the browser for HEIC photos and some video formats, but they're still sorted.
