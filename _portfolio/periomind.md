---
layout: single
title: "PerioMind — AI for Periodontal Imaging"
excerpt: "Human-in-the-loop AI for periodontal imaging, quantitative bone-loss assessment, and dental education.<br/><img src='/images/thumbnail00.png' alt='PerioMind workstation'>"
collection: portfolio
permalink: /portfolio/periomind/
author_profile: true
---




## Human-in-the-Loop AI for Periodontal Imaging and Dental Education

**PerioMind** is an AI-assisted periodontal imaging workstation that integrates deep learning, transformer-based anatomical landmark detection, interactive annotation, and quantitative radiographic assessment within a unified software environment.

The project explores how artificial intelligence can support dental imaging research and education while retaining human oversight of AI-generated predictions.

## Software Demonstration

<div style="margin: 25px 0;">
  <video controls playsinline preload="none"
       poster="{{ site.baseurl }}/images/thumbnail00.png"
       style="width: 100%; border-radius: 8px; background: #101820;">

    <source src="{{ site.baseurl }}/assets/videos/PerioMind_Clean_Audio.mp4"
            type="video/mp4">
    Your browser does not support HTML5 video.
  </video>
  <p style="font-size: 0.85em; text-align: center; color: #777;">
    PerioMind: Narrated demonstration of the integrated AI-assisted workflow.
  </p>
</div>

## Core Capabilities

- **Tooth instance segmentation:** Automated identification and segmentation of individual teeth using deep learning.
- **Anatomical landmark detection:** Tooth-conditioned transformer-based prediction of the cementoenamel junction, root apex, and alveolar crest.
- **Human-in-the-loop refinement:** Interactive correction of AI-generated masks and anatomical annotations.
- **Quantitative assessment:** Geometry-based estimation of relative radiographic bone loss.
- **Dental education:** Interactive anatomical annotation and measurement exercises.
- **Research reporting:** Persistent analysis sessions and exportable quantitative results.

## Technical Architecture

The computational framework integrates:

- Mask R-CNN for tooth instance segmentation.
- SegFormer-based transformer architecture for anatomical feature extraction.
- Tooth-conditioned queries and cross-attention for anatomical prediction.
- Geometry-based quantitative measurement.
- PyTorch, PySide6, and PyQtGraph for model implementation and interactive visualization.

## Research and Educational Relevance

PerioMind provides a foundation for investigating explainable and human-guided AI in dental imaging, quantitative periodontal assessment, and interactive dental education.

*This software is a research and educational prototype and has not been clinically validated for diagnostic use.*
