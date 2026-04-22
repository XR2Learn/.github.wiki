# Scientific Validity

> **Target audience**: researchers, XR designers, developers, data scientists, project managers

---

## Overview

Robust personalization and affect modelling in XR environments depend not only on sophisticated machine learning pipelines, but fundamentally on **data quality, annotation reliability, and scientific validity**.

Within XR2Learn, extensive experimentation demonstrated that model performance is highly sensitive to:

- Temporal alignment between signals and annotations  
- Annotation consistency and interpretability  
- Label noise and ambiguity  
- Dataset-level quality control  

This section documents the lessons learned, diagnostic procedures, and recommended best practices for collecting and validating physiological and behavioural data in XR environments.

---

## Why data governance matters

Even technically sound pipelines can produce near-chance performance when:

- Labels are temporally misaligned with physiological responses  
- Default UI values are interpreted as valid annotations  
- Annotations fluctuate faster than plausible affective dynamics  
- Labels lack physiological grounding  

Model quality cannot exceed label quality.

Ensuring scientific validity requires validating the **data itself** before validating the model.

---

## Key lessons learned

### 1 - Temporal alignment is critical

Physiological responses evolve over seconds.

Mapping subjective feedback directly to short, fixed-length windows can create artificial label instability.

**Recommendation:**
- Use event-based windows aligned to meaningful XR events  
- Prefer coarser annotation resolution when appropriate  
- Avoid window-level hard classification without verifying stability  

---

### 2 - Avoid ambiguous or default inputs

Midpoint slider values (e.g., 0.5) often reflect non-response rather than a neutral state.

These introduce systematic noise.

**Recommendation:**
- Avoid default midpoint values  
- Require active confirmation  
- Include explicit “no response / unsure” options  
- Monitor annotation distributions during collection  

---

### 3 - Check temporal label stability

Rapid label changes between consecutive windows often indicate annotation instability rather than genuine affect transitions.

**Diagnostic tool: Flip-rate analysis**

- Compute proportion of consecutive windows with label changes  
- Flag sessions with implausibly high instability  

---

### 4 - Verify feature–label alignment

If physiological markers do not differ meaningfully across labels, the annotation scheme may lack grounding.

**Diagnostic tools:**

- Statistical tests on canonical physiological features  
- Correlation analysis with continuous labels  
- Dimensionality reduction visualisations  

---

### 5 - Always run a permutation test in early stages of the data collection

A permutation test checks whether performance exceeds chance under label randomisation.

If real-label performance overlaps with permuted-label performance, the dataset likely lacks a learnable signal.

This is a minimal scientific validity requirement.

---

## Recommended data validation workflow

Data validation should not be postponed until the modelling phase.  
Where possible, these diagnostics should be applied **early during data collection**, on pilot sessions or small data batches, to detect potential issues and adjust the protocol before large-scale data acquisition.

A set of reusable diagnostic tools implementing the workflow below is available in the [Personalization Enablers — Experimental Pipeline](https://github.com/XR2Learn/Personalization-Enablers-Experimental-Pipeline) repository, using the WESAD and AKTIVES datasets as use cases.

An iterative validation approach is recommended:

1. Preprocess signals using a reproducible pipeline  
2. Inspect class distributions and identify ambiguous or dominant default labels  
3. Compute flip-rate statistics to assess temporal stability  
4. Perform a permutation test to verify the presence of a learnable signal  
5. Inspect feature–label separability and physiological interpretability  
6. Document dataset quality metrics and track them across collection waves  

If early diagnostics reveal:

- Near-chance performance under permutation testing  
- High temporal instability (excessive flip rates)  
- Weak or non-interpretable feature–label alignment  

then the annotation protocol, windowing strategy, or UX design should be revised before continuing data collection.

Only proceed to large-scale modelling when:

- Performance meaningfully exceeds permutation baselines  
- Labels exhibit plausible temporal stability  
- Feature–label relationships are interpretable and physiologically coherent  

This iterative approach reduces the risk of investing resources in datasets that are structurally unsuitable for supervised affect modelling. 

---

## Multi-source labelling

Subjective self-reports alone are fragile.

Combine:

- Self-reports  
- Gameplay metrics (errors, timing, performance)  
- Behavioural logs  
- Optional expert annotations  

Multi-source evidence improves robustness and reduces annotation noise.

---

## Annotation UX design guidelines

Annotation interface design directly affects label reliability.

Recommendations:

- Avoid default values  
- Avoid rapid forced updates  
- Provide semantic anchors (examples of boredom, engagement, frustration)  
- Consider delayed confirmation  
- Minimise cognitive load during XR tasks  

Annotation design is a scientific design decision.

---

## Quality gates and early diagnostics

Introduce dataset-level quality gates before model training:

- Threshold on acceptable flip-rate  
- Minimum per-class sample counts  
- Balanced class distribution checks  
- Feature–label correlation sanity checks  

Sessions failing these criteria should be flagged or excluded.

---

## Motion data considerations

For motion-based affect modelling:

- Sparse head-and-hands data may entangle identity and emotion  
- Style-transfer augmentation may help under-sample scarcity  
- Cross-subject generalisation requires careful identity disentanglement  

Augmentation is not a substitute for reliable annotations.

---

## Validated vs. non-validated components

### Validated

- Signal preprocessing pipeline  
- Feature extraction methods  
- Evaluation protocol  
- Diagnostic tools  

### Not validated under weak labels

- Window-level supervised affect modelling using noisy annotations  

This distinction prevents misattribution of failure to modelling rather than data.

---

## Scientific contribution

XR2Learn contributes:

- A reproducible preprocessing and evaluation pipeline  
- A structured diagnostic framework for label reliability  
- Practical annotation guidelines for immersive environments  

These tools are reusable beyond XR2Learn and applicable to:

- Wearable sensing research  
- Affective computing  
- XR behavioural analytics  
- Human-centred AI systems  

---

## Practical rule

> Do not trust model performance before validating label quality.

---

← Back to [XR2Learn Platform](https://github.com/XR2Learn/.github/wiki)