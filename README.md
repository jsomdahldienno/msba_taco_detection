# msba_taco_detection
Taco Object Detection Project

This repository contains the code for Part A and Part B of the MSBA 503 Take-Home Assignment.
The project applies two deep learning object detection models—Faster R-CNN (ResNet50-FPN) and RetinaNet (ResNet50-FPN)—to a collection of taco images and compares their performance.

(1)
Both models were applied to a series of taco images, and their performance was evaluated based on:

Inference time

Number of objects detected

Average detection confidence

Because "taco" is not part of the COCO dataset used to train these models, the algorithms mapped the tacos to visually similar classes (e.g., pizza, sandwich, hot dog). The full comparison table is included in the notebook and exported as taco_model_comparison.csv.

(2)
Additional non-deep-learning features were extracted, including image dimensions, color distributions, and dominant colors. Contextual objects (e.g., bowls, utensils) were also counted to enhance scene-level interpretation.
