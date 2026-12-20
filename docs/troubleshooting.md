# Troubleshooting

| Problem | Solution |
| --- | --- |
| Cell 5 shows `Device: cpu` | Select **Runtime > Change runtime type > T4 GPU**. Upload the PDF again, and start from cell 1. |
| `Generator download failed` | Google Drive can limit downloads. Download the generator file from the [model readme](https://github.com/qweasdd/manga-colorization-v2#automatic-colorization), and upload it to the path in the error. Do not unzip it. |
| `Denoiser download failed` | No action is necessary. The notebook continues without the denoiser. |
| `Upload your PDF to ...` | Upload the PDF to that path, or change `PDF_PATH` in cell 1. |
| `size is not divisible by 32` | Set `SIZE` to a multiple of 32, for example 576 or 768. |
| CUDA out of memory | Decrease `SIZE`. Then restart the session and run all cells. |
| `... pages are complete. Run cell 6 again.` | Run cell 6 again. It continues from the last page. |
| Colors are incorrect | This is a limit of the model. Try a cleaner scan or a different `SIZE`. |

Cell 4 deletes the pages in `raw_pages` and `colored_pages`. Do not run it again if you want to keep the colored pages.

If you change `SIZE`, `USE_DENOISER`, or `KEEP_LINEART`, run the notebook again from cell 1.
