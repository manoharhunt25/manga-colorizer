# Manga Colorizer

Add color to a black-and-white manga PDF with a free Google Colab GPU.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/manoharhunt25/manga-colorizer/blob/main/manga_colorizer.ipynb)

The notebook changes each PDF page into an image, colors it with [manga-colorization-v2](https://github.com/qweasdd/manga-colorization-v2), and makes a new PDF.

## Features

- **PDF in, PDF out.** You do not have to prepare the images.
- **Sharp lines and text.** The notebook puts the color below the original line art.
- **Page skip.** You can keep pages that already have color.
- **Continue after a stop.** Run the color cell again, and it continues from the last page.
- **One model load.** The model loads one time, not one time for each page.

## Quick start

1. Open `manga_colorizer.ipynb` with the Colab button above.
2. Select **Runtime > Change runtime type > T4 GPU**.
3. Upload your PDF to `/content` and name it `manga.pdf`. As an alternative, change `PDF_PATH` in cell 1.
4. Select **Runtime > Run all**.
5. Make sure that cell 5 shows `Device: cuda`.

The last cell downloads `manga_color.pdf`.

## Settings

Change these values in cell 1.

| Setting | Default | Function |
| --- | --- | --- |
| `PDF_PATH` | `/content/manga.pdf` | The input PDF |
| `OUTPUT_PDF` | `<input name>_color.pdf` | The output PDF |
| `SKIP_PAGES` | `set()` | Pages to copy without a change, for example `{1, 2, 3}` |
| `SIZE` | `576` | The model input width. It must be a multiple of 32 |
| `USE_DENOISER` | `False` | Removes noise from JPEG scans before the color step |
| `KEEP_LINEART` | `True` | Keeps the original lines and text. `False` gives the small model output |

## How it works

```mermaid
flowchart LR
    A[Input PDF] --> B[Page images]
    B --> C[Color model on the GPU]
    B --> D[Original line art]
    C --> E[Color and lines together]
    D --> E
    E --> F[Color PDF]
```

Read [How it works](docs/how-it-works.md) for the details, and [Troubleshooting](docs/troubleshooting.md) if a cell fails.

## Limits

- The model guesses the colors. It does not know the characters.
- The color of one character can change from page to page.
- The model gives better results on clean scans.

## Credits and license

- The color model and its weights are from [qweasdd/manga-colorization-v2](https://github.com/qweasdd/manga-colorization-v2). The notebook downloads them. This repository does not contain them.
- The denoiser in that project is FFDNet by Matias Tassano. Its source files have a GPL v3 notice.
- This repository does not have a license file yet.

Use only PDFs that you have the right to use. Do not share colored copies of copyrighted manga without permission.

---

Product of M7 FOUNDRY
