# Deep Learning Super-Resolution for ToF-SIMS Imaging
Research Intern, Korea Research Institute of Standards and Science (KRISS) · Jun. – Aug. 2026
Python · PyTorch · ESRGAN

> Code and data belong to KRISS and are not public. This note covers the approach and what I learned.

## Problem
ToF-SIMS is a surface analysis technique that maps chemical composition across a sample, but its spatial resolution is limited. The goal was to raise the spatial resolution with a deep learning super-resolution model.

## Approach
- **Data pipeline**: Converted large raw instrument data (8.7 GB, ~436M events) into images for training.
- **Realistic training pairs**: Modeled image blur from calibration measurements to create low/high-resolution pairs, and compared it with an assumed blur model.
- **Training**: Transfer learning from a pretrained ESRGAN in two stages: pixel loss first, then GAN fine-tuning.

## Issues I found and fixed
- **Double-counted blur**: The synthetic low-resolution inputs were blurred twice, which over-blurred them. I traced the error in the degradation pipeline and fixed it.
- **Data leakage**: Neighboring tiles from the same image are spatially correlated, so a random tile split leaked information between train and test. I proposed a spatial train/test split.

## What I learned
- The degradation model used to build training pairs matters as much as the network.
- In imaging data, an evaluation split has to respect spatial correlation, or the scores look better than they really are.
- Working with a domain expert in a different field to turn physical measurements into model assumptions.
