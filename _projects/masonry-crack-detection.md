---
title: "Crack Detection for Masonry Surfaces"
excerpt: "Deep learning for crack classification and segmentation on photos of masonry walls, with open code and data."
date: 2021-05-01
header:
  teaser: /assets/projects/masonry-crack-detection/teaser.jpg
  teaser_alt: "Three views of a masonry wall with the detected crack marked in red"
topic: "Computer Vision"
featured: true
toc: false
links:
  - label: "Code on GitHub"
    url: https://github.com/dimitrisdais/crack_detection_CNN_masonry
  - label: "Medium article"
    url: https://medium.com/data-science/deep-learning-with-python-for-crack-detection-eceeeb3e182e
  - label: "Paper"
    url: https://doi.org/10.1016/j.autcon.2021.103606
---

This study examines deep learning techniques for crack detection on images of masonry walls, using a dataset with complex backgrounds and various crack types and sizes.

![Three views of a masonry wall with the detected crack marked in red](/assets/projects/masonry-crack-detection/crack-segmentation.webp)

With transfer learning, cracks were detected with **95.3% accuracy** on patch level and a **79.6% F1 score** on pixel level.

The repository contains the crack segmentation code and a subset of the dataset.
