# SFET: Structure-Frequency Enhancement Transformer for Remote Sensing Image Super-Resolution

Official project page for **SFET**, a structure-frequency enhancement transformer for remote sensing image super-resolution.

> **Status**: This manuscript is being prepared for submission to *Neurocomputing*.
> The source code and pretrained models **will be released upon acceptance** of the manuscript.

## Abstract

Self-attention enables Transformers to model long-range dependencies in remote sensing image super-resolution. Standard global self-attention computes pairwise relationships between all spatial positions and is therefore computationally expensive, whereas window attention confines direct interactions to positions within the same window. We propose the Structure-Frequency Enhancement Transformer (SFET), which combines local structure aggregation with frequency-guided global correlation. Local Structure Aggregation Attention (LSAA) supplements within-window aggregation with information from contiguous neighborhoods. Global Frequency Correlation Attention (GFCA) uses frequency-modulated features to aggregate context across spatially separated regions. The Adaptive Spatial Interaction Module (ASIM) then refines the aggregated features through local spatial interaction and gating. We compare SFET with CNN-, Transformer-, and Mamba-based methods, including several current state-of-the-art (SOTA) models, on public remote sensing benchmarks. SFET achieves the best overall results in reconstruction accuracy, structural similarity, and perceptual quality while maintaining a competitive parameter count and computational cost.

## Highlights

- A structure-frequency enhancement transformer tailored to remote sensing image super-resolution.
- Comprehensive comparisons with recent state-of-the-art CNN-, Transformer-, and Mamba-based methods.
- Evaluations using full-reference metrics, no-reference perceptual metrics, parameter and FLOPs analysis, and ablation studies.

## Datasets

The following public datasets are used in this work. Please download them from their original sources:

- AID
- DOTA
- LEVIR
- VEDAI

## Code Release Plan

- [ ] Training and inference code (release after acceptance)
- [ ] Pretrained models (release after acceptance)
- [ ] Evaluation scripts (release after acceptance)

## Contact

Yifan Xiao: xiaoyifan@nudt.cn
