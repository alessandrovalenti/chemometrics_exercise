# Chemometric Analysis of Sensor Drift  
### PCA vs PLS-DA on the Gas Sensor Array Drift Dataset

## Overview
This repository contains a lightweight chemometric analysis of 6 different gases using the data from:
https://archive.ics.uci.edu/dataset/224/gas+sensor+array+drift+dataset

The focus is on building a simple classifier for the 6 gases taking into account the sensor drifts at different measurements times

Two pipelines are compared:
- **PCA + logistic regression**
- **PLS-DA (PLS with one-hot labels) + logistic regression**

Evaluation is performed using a **leave-one-batch-out** protocol to emulate realistic deployment under sensor drift

---

## Dataset
- Multivariate features extracted from an array of gas sensors
- Multiple acquisition batches collected over time
- Known **sensor drift** between batches
- Multi-class classification task (gas identification)


---

##  Protocol
- Each batch is treated as a distinct domain
- Models are trained on all but one batch and evaluated on the held-out batch
- Features are standardized using **training data statistics only**
- Performance is evaluated as a function of the number of latent variables

This protocol highlights failure modes that are typically hidden by random cross-validation

---

## Evaluation strategy
Performance is analyzed at multiple levels:
- **Global metrics**: accuracy and macro-averaged F1
- **Batch-level analysis**: comparison across held-out batches
- **Class-level diagnostics**: precision, recall, and F1 per label

This allows us to distinguish:
- regimes where PCA is sufficient (variance aligned with class structure)
- regimes where PLS-DA improves robustness
- persistent failure cases indicating deeper sensor drift

---

## Key observations
- PCA provides a strong and interpretable baseline when dominant variance directions are class-informative
- PLS-DA improves performance in several challenging batches by exploiting supervised information
- At least one batch (1) remains a failure case for both approaches, indicating a structured batch shift that cannot be resolved by linear projections alone

