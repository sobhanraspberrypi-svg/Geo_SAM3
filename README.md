# SAM3 GeoSegment

**Foundation-model geospatial segmentation** — SAM3 (Segment Anything Model 3) applied to satellite imagery, GeoTIFF rasters, and normal photographs via text and box prompts.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/SAM3-GeoSegment/blob/main/notebooks/SAM3_GeoSegment.ipynb)

---

## What This Does

| Feature | Description |
|---|---|
| 🖼️ Single text prompt | Segment one class from any image (e.g. `"men"`, `"car"`) |
| 🖼️🖼️ Multi text prompt | Segment multiple classes simultaneously |
| 🖱️ Interactive box prompt | Draw bounding boxes to guide segmentation |
| 🛰️ GeoTIFF input | Load `.tif` rasters via `rasterio`, convert to RGB for SAM3 |
| 🗺️ Shapefile overlay | Load `.shp` vector files onto interactive `folium` maps |
| 📦 Multi-class mask export | Save segmentation results as georeferenced GeoTIFF |

---

## Quickstart (Google Colab)

### 1. Store your HuggingFace Token Securely

> ⚠️ **Never paste your token directly in the notebook.** Use Colab Secrets instead.

1. Open the **Secrets** panel (🔑 key icon in the left sidebar)
2. Click **Add new secret**
3. Set **Name** = `HF_TOKEN`
4. Paste your token as the **Value**
5. Enable **Notebook access** for this secret

The notebook reads it like this — no token is ever written to any file:

```python
import os
from google.colab import userdata
os.environ["HF_TOKEN"] = userdata.get("HF_TOKEN")
```

### 2. Open the Notebook

Click the **Open in Colab** badge above, or go to:

```
File → Open notebook → GitHub → paste this repo URL
```

### 3. Set Runtime to GPU

```
Runtime → Change runtime type → T4 GPU
```

### 4. Mount Google Drive

Run the **Drive mount cell** and place your data under:

```
MyDrive/Colab/
    Raster/    ← .tif files
    Vector/    ← .shp files
    Images/    ← .jpg / .png files
```

---

## Repository Structure

```
SAM3-GeoSegment/
├── notebooks/
│   └── SAM3_GeoSegment.ipynb   # Main notebook
├── requirements.txt             # Python dependencies
├── .gitignore                   # Excludes keys, data, model weights
└── README.md
```

---

## Dependencies

Install locally (optional — Colab handles this in-notebook):

```bash
pip install -r requirements.txt
```

SAM3 itself is installed from source:

```bash
git clone https://github.com/facebookresearch/sam3.git
cd sam3
pip install -e ".[notebooks]"
```

---

## Notebook Sections

| Section | Content |
|---|---|
| 1 | Environment setup, GPU check, dependency install |
| 2 | Load SAM3 model + processor |
| 3 | Utility functions (`from_sam`, `annotate`) |
| 4 | Google Drive mount |
| 5 | Interactive folium map with Google Satellite basemap |
| 6 | Shapefile (.shp) overlay |
| 7 | GeoTIFF (.tif) overlay |
| 8 | SAM3 text prompt — single & multi class |
| 9 | SAM3 interactive box prompt |
| 10 | SAM3 on GeoTIFF rasters with multi-class segmentation |
| 11 | Export multi-class mask as georeferenced GeoTIFF |

---

## Security Notes

- ✅ HF token loaded from **Colab Secrets** only — never stored in files
- ✅ `.gitignore` excludes `.env`, raster/vector data, and model weights
- ✅ No credentials anywhere in the notebook or repo

---

## License

MIT — see [LICENSE](LICENSE)

---

## Acknowledgements

- [Meta AI — Segment Anything Model 3](https://github.com/facebookresearch/sam3)
- [Supervision](https://github.com/roboflow/supervision)
- [Rasterio](https://rasterio.readthedocs.io/)
- [GeoPandas](https://geopandas.org/)
