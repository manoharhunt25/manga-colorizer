# How it works

| Cell | Function |
| --- | --- |
| 1 | Sets the file paths and options |
| 2 | Downloads the model code and installs the packages |
| 3 | Downloads the model weights from Google Drive |
| 4 | Changes each PDF page into a PNG image in `raw_pages` |
| 5 | Loads the model on the GPU |
| 6 | Colors each page and saves it in `colored_pages` |
| 7 | Makes the color PDF and downloads it |

## The color step

1. The notebook makes the page smaller. Most pages become 576 pixels wide.
2. The model reads the brightness of the page and predicts the colors.
3. The notebook makes the color image as large as the original page.
4. The notebook changes both images to the LAB color space. In LAB, the L channel is the brightness, and the A and B channels are the color.
5. The notebook uses L from the original page, and A and B from the model. This keeps the lines and text sharp.

If `KEEP_LINEART` is `False`, the notebook stops after step 2 and saves the small image.

## Changes to the model behavior

The notebook does not edit the model code on the disk. It makes two changes in memory:

- **Denoiser:** The original code always loads the denoiser weights, also with the `-nd` option. The notebook skips the denoiser when `USE_DENOISER` is `False`.
- **Weight loader:** PyTorch 2.6 and later use a safe loader by default. The notebook tries the safe loader first. If it fails, the notebook uses the full loader, which can run code from the file. Use only the official weights.
