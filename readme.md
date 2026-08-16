<img width="1280" height="720" alt="banner1" src="https://github.com/user-attachments/assets/dd7dd623-ee17-451a-9846-85067b2d5d77" />

Synthetic Glass & Transparent Packaging Dataset (YOLO BBox + Segment)

A photorealistic synthetic dataset engineered for computer vision models struggling with transparent materials, specular highlights, and surface refractions under harsh lighting conditions.

This repository contains a **5-image sample slice** with dual ground-truth annotations so you can test pipeline compatibility instantly.

## 🛒 Download the Full Production Dataset (240 Images)

To fine-tune or evaluate your models on the complete dataset, access the full pack on Gumroad:

👉 **[Download Full Dataset on Gumroad ($49)](https://5940734191807.gumroad.com/l/vjlhry)**

### Full Dataset Specifications
* **240 Renders @ 1024x1024:** 200 Train / 40 Val native resolution split.
* **Dual Ground-Truth Annotations:** Includes both 2D Bounding Boxes (`labels_box/`) and Multi-Point Instance Polygons (`labels_segment/`).
* **Zero Annotation Noise:** Rendered directly from physics-based 3D assets—no manual labeling errors.
* **Commercial Single-Team License:** Royalty-free commercial usage rights to train, evaluate, and deploy models.

---

## Repository Structure

```text
.
├── data/
│   ├── images/          # Sample 1024x1024 JPEG renders
│   ├── labels_box/      # YOLO format bounding box annotations (.txt)
│   └── labels_segment/  # YOLO format instance segmentation polygons (.txt)
├── src/
│   └──visualize_sample.py  # Script to draw bounding box and polygon overlays
└── README.md
