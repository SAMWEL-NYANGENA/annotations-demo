#  Annotation Workflow Demo (CVAT + LabelMe)

In real-world ML projects, the **annotation process is iterative**:  
1. Annotate a small set of images manually.  
2. Train a model on this seed data.  
3. Use the model to pre-annotate more images.  
4. Correct the mistakes and refine labels.  
5. Repeat until the dataset is high-quality.  

This repo demonstrates that workflow with **two tools**:  
- **CVAT** → bounding boxes and polygons for object detection.  
- **LabelMe** → segmentation masks for pixel-level annotations.  
Both tools allow exporting annotations in multiple formats (YOLO, COCO, Pascal VOC, Mask JSON, etc.), making them flexible for any training pipeline.

---

##  Demos
I annotated a small portion of the dataset, trained a model to help annotate the rest, and then corrected its mistakes in a loop. This saves time and money.  
Annotations can be exported in multiple formats (COCO, YOLO, Pascal VOC, etc.).

### CVAT Annotation (Bounding Boxes / Polygons)
![CVAT Demo](cvat_annotations.gif)

### LabelMe Annotation (Segmentation Masks)
![LabelMe Demo](labelme_annotations.gif)

---

##  Business Use Case
- **Healthcare** → Create segmentation masks for lung diseases or tumors on CT/X-ray scans.  
- **Autonomous Vehicles** → Annotate bounding boxes/polygons for pedestrians, signs, and vehicles.  
- **Agriculture** → Label crops vs weeds for smart farming applications.  
- **Retail & Security** → Annotate faces, objects, and products for surveillance or inventory tracking.  

---

##  Tools Used
- [CVAT](https://cvat.org) – Open-source annotation tool for bounding boxes/polygons  
- [LabelMe](https://github.com/wkentaro/labelme) – Annotation tool for segmentation masks  
- [ScreenToGif](https://www.screentogif.com/) – Recording tool for creating the demos  

---

##  Workflow Flexibility
- **Export Formats Supported**: YOLO, COCO, Pascal VOC, LabelMe JSON, TFRecords, etc.  
- **Model-Assisted Annotation**: The workflow highlights how models can be used to **speed up the labeling process** by auto-suggesting annotations that are then corrected by humans.  

---

##  Note
This repo is for demonstration purposes only. The GIFs highlight how annotation tools are used in practical ML workflows, not a complete dataset.
