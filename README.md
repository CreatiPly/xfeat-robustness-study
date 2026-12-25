# XFeat Robustness Study: A Comparative Evaluation of XFeat, SIFT and ORB under Image Degradation

## 1. Project Overview

This project presents a controlled robustness evaluation of three local feature detection and description methods: **XFeat, SIFT and ORB**, focusing on their performance in image matching and homography estimation under different image degradation conditions.

The study evaluates how brightness changes, Gaussian blur, Gaussian noise, salt-and-pepper noise, and combined degradations affect the accuracy and reliability of homography estimation.

Unlike approaches that train or fine-tune a model, this project evaluates the official pretrained XFeat model against traditional feature methods using a consistent experimental framework.

The experiments use the HPatches benchmark dataset, covering 580 reference-target image pairs across illumination and viewpoint sequences.

**Research question:**

How robust are XFeat, SIFT and ORB for homography estimation under different types and severities of image degradation?

## 2. Benchmark and Related Work

The deep-learning-based feature method evaluated in this study is:

**XFeat: Accelerated Features for Lightweight Image Matching (CVPR 2024).**

- Paper: https://arxiv.org/abs/2404.19174
- Official implementation: https://github.com/verlab/accelerated_features

The study compares XFeat against two established handcrafted feature methods:

- Scale-Invariant Feature Transform (SIFT).
- Oriented FAST and Rotated BRIEF (ORB).

## 3. Dataset

**HPatches: A Benchmark for Evaluating Local Descriptors and Local Feature Methods**

Dataset: https://github.com/hpatches/hpatches-dataset

The full HPatches dataset was used.

| Dataset property | Description |
|---|---|
| Total sequences | 116 |
| Illumination sequences | 57 |
| Viewpoint sequences | 59 |
| Reference images per sequence | 1 |
| Target images per sequence | 5 |
| Total reference-target pairs | 580 |
| Reference image | `1.ppm` |
| Target images | `2.ppm` to `6.ppm` |
| Ground-truth homographies | `H_1_i` |

The reference image remains unchanged, while the corresponding target image is subjected to the specified degradation. The original ground-truth homography is used to evaluate the estimated transformation.

This controlled setup allows the evaluation of feature matching and homography estimation under progressively different image conditions.

## 4. Feature Extraction and Matching Methods

### 4.1 XFeat

- Official pretrained XFeat implementation.
- No additional training or fine-tuning.
- Maximum feature count: 4096.
- Descriptor dimensionality: 64.
- RGB input.

### 4.2 SIFT

- OpenCV SIFT implementation.
- Maximum feature count: 4096.
- Grayscale input.
- Brute-force matching using L2 distance and cross-check.

### 4.3 ORB

- OpenCV ORB implementation.
- Maximum feature count: 4096.
- Grayscale input.
- Brute-force matching using Hamming distance and cross-check.

All methods are evaluated using the same dataset pairs and degradation conditions.

## 5. Experimental Conditions

A total of **24 experimental conditions** were evaluated. These conditions are divided into the original nine brightness/blur experiments and fifteen extended degradation experiments.

### 5.1 Original Brightness and Blur Conditions

The original experiment uses a controlled combination of Gaussian blur and brightness attenuation.

| Condition | Gaussian Blur (σ) | Brightness Multiplier | Description |
|---|---:|---:|---|
| C1 | 0 | 1.0 | Clean baseline |
| C2 | 0 | 0.7 | Moderate brightness reduction |
| C3 | 0 | 0.4 | Strong brightness reduction |
| C4 | 1 | 1.0 | Mild Gaussian blur |
| C5 | 1 | 0.7 | Mild blur + moderate brightness reduction |
| C6 | 1 | 0.4 | Mild blur + strong brightness reduction |
| C7 | 2 | 1.0 | Stronger Gaussian blur |
| C8 | 2 | 0.7 | Stronger blur + moderate brightness reduction |
| C9 | 2 | 0.4 | Stronger blur + strong brightness reduction |

C1 serves as the clean reference baseline for the robustness and performance-retention analysis.

### 5.2 Extended Brightness Conditions

| Condition | Degradation type | Description |
|---|---|---|
| B1 | Brightness | Very strong brightness reduction |
| B2 | Brightness | Moderate brightness increase |
| B3 | Brightness | Strong brightness increase |

### 5.3 Extended Gaussian Blur Conditions

| Condition | Degradation type | Gaussian Blur (σ) |
|---|---|---:|
| BL1 | Strong Gaussian blur | 3 |
| BL2 | Very strong Gaussian blur | 4 |

### 5.4 Gaussian Noise Conditions

Additive Gaussian noise is applied to the target images with progressively increasing noise levels.

| Condition | Noise type | Noise standard deviation (σ) |
|---|---|---:|
| N1 | Gaussian noise | 5 |
| N2 | Gaussian noise | 10 |
| N3 | Gaussian noise | 20 |
| N4 | Gaussian noise | 30 |

### 5.5 Salt-and-Pepper Noise Conditions

Salt-and-pepper noise is introduced at progressively increasing pixel densities.

| Condition | Noise type | Noise density |
|---|---|---:|
| SP1 | Salt-and-pepper | 1% |
| SP2 | Salt-and-pepper | 3% |
| SP3 | Salt-and-pepper | 5% |

### 5.6 Combined Degradation Conditions

These conditions combine multiple degradation operations to evaluate performance under more challenging image conditions.

| Condition | Gaussian Blur (σ) | Brightness Multiplier | Gaussian Noise (σ) |
|---|---:|---:|---:|
| E1 | 2 | 0.5 | 10 |
| E2 | 3 | 1.3 | 20 |
| E3 | 4 | 0.4 | 30 |

The combined conditions change multiple degradation parameters simultaneously. Consequently, their results represent combined degradation effects rather than the isolated contribution of an individual parameter.

### 5.7 Experimental Summary

| Experiment category | Number of conditions |
|---|---:|
| Original brightness and blur | 9 |
| Extended brightness | 3 |
| Strong Gaussian blur | 2 |
| Gaussian noise | 4 |
| Salt-and-pepper noise | 3 |
| Combined degradation | 3 |
| **Total** | **24** |

Each condition is evaluated using all 580 HPatches reference-target pairs and all three feature methods.

Total evaluations:

24 conditions × 580 image pairs × 3 methods = **41,760 method-condition-pair evaluations**.

## 6. Homography Estimation and Evaluation Metrics

The estimated feature correspondences are used to calculate a homography matrix.

The experiments use OpenCV's `findHomography` with the USAC_MAGSAC estimator.

| Parameter | Configuration |
|---|---|
| Homography estimator | USAC_MAGSAC |
| Reprojection threshold | 1.5 pixels |
| Maximum iterations | 10,000 |
| Confidence | 0.999 |

The estimated homography is compared with the ground-truth homography using the displacement of the four image corners.

### Evaluation Metrics

**Mean Homography Accuracy (MHA)**

The percentage of evaluated image pairs whose corner error falls below a specified threshold.

Three thresholds are used:

- MHA@3: Corner error below 3 pixels.
- MHA@5: Corner error below 5 pixels.
- MHA@7: Corner error below 7 pixels.

Failed homography estimates are counted as unsuccessful evaluations.

**Additional metrics**

- Mean corner error.
- Median corner error.
- Number of feature matches.
- Number of homography inliers.
- Inlier ratio.
- Homography estimation failures.
- Runtime, where available.

## 7. Experimental Results

The completed experiments show that XFeat achieves the highest overall homography accuracy across the evaluated degradation conditions.

### 7.1 Overall Performance Across 24 Conditions

The following values represent averages across the 24 condition-level results.

| Method | MHA@3 (%) | MHA@5 (%) | MHA@7 (%) |
|---|---:|---:|---:|
| **XFeat** | **77.69** | **87.11** | **90.59** |
| SIFT | 64.73 | 74.28 | 77.89 |
| ORB | 58.79 | 70.32 | 74.74 |

XFeat achieves an average MHA@3 improvement of:

- 12.96 percentage points over SIFT.
- 18.90 percentage points over ORB.

XFeat outperforms both traditional methods across the aggregate 24-condition comparison.

### 7.2 Performance Across Degradation Categories

Average MHA@3 for each degradation category:

| Degradation category | XFeat (%) | SIFT (%) | ORB (%) |
|---|---:|---:|---:|
| Brightness | **80.69** | 65.11 | 61.38 |
| Combined degradation | **63.28** | 38.51 | 37.70 |
| Gaussian noise | **79.74** | 77.11 | 70.52 |
| Salt-and-pepper noise | **77.82** | 75.69 | 64.94 |
| Strong Gaussian blur | **75.86** | 45.69 | 32.76 |

XFeat achieves the highest average MHA@3 in all five degradation categories.

The largest differences are observed under strong Gaussian blur and combined degradation.

### 7.3 Performance Retention Against Clean Baseline

The clean condition C1 is used as the reference for evaluating performance retention.

| Method | Average MHA@3 retention |
|---|---:|
| **XFeat** | **95.49%** |
| SIFT | 79.90% |
| ORB | 80.97% |

Average MHA@3 change across the 23 degraded conditions relative to C1:

| Method | Average change (percentage points) |
|---|---:|
| XFeat | -3.67 |
| SIFT | -16.12 |
| ORB | -13.68 |

These results indicate that XFeat retains a larger proportion of its clean-baseline accuracy under the evaluated degradations.

### 7.4 Matching Quality

Average matching statistics across the 24 conditions:

| Method | Average matches | Average inliers | Average inlier ratio |
|---|---:|---:|---:|
| XFeat | **1686.35** | **549.03** | 0.2743 |
| SIFT | 707.24 | 273.30 | **0.3117** |
| ORB | 946.13 | 308.48 | 0.2617 |

XFeat produces the largest average number of matches and inliers.

However, SIFT has the highest average inlier ratio. Therefore, XFeat's performance advantage should not be attributed to a higher inlier ratio. The number, quality and spatial distribution of correspondences are all relevant to homography estimation.

### 7.5 Homography Estimation Failures

Across 13,920 evaluations per method:

| Method | Failed homographies | Failure rate |
|---|---:|---:|
| **XFeat** | **0** | **0.00%** |
| SIFT | 162 | 1.16% |
| ORB | 125 | 0.90% |

Under the specific feature matching and USAC_MAGSAC configuration used in this study, XFeat produces no failed homography estimates in the evaluated conditions.

This result applies to the present experimental setup and should not be interpreted as a universal guarantee of failure-free estimation.

### 7.6 Relationship Between Inlier Count and Corner Error

Spearman correlation between inlier count and median corner error across the 24 condition-level observations:

| Method | Spearman correlation |
|---|---:|
| XFeat | -0.9826 |
| SIFT | -0.9791 |
| ORB | -0.9678 |

All three methods show a strong negative monotonic association: conditions with more inliers tend to have lower median corner errors.

These correlations do not establish a causal relationship.

## 8. Results Visualization

Representative figures from the completed experiments are included in the repository.

| Figure | Description |
|---|---|
| Figure 1 | MHA@3 across all 24 conditions |
| Figure 2 | MHA@5 across all 24 conditions |
| Figure 3 | MHA@7 across all 24 conditions |
| Figure 4 | MHA@3 retention against clean baseline |
| Figure 5 | Category-level MHA@3 |
| Figure 6 | Category-level MHA@5 |
| Figure 7 | Category-level MHA@7 |
| Figure 8 | MHA@3 progression under increasing degradation severity |
| Figure 9 | Homography estimation failures |

The figures are available in the project's results/figures directory.

## 9. Implementation and Reproducibility

The project is implemented in Python using the following technologies:

- Python
- PyTorch
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Jupyter Notebook
- Google Colab

The project contains separate notebooks for experimental execution and results analysis.

**Experiment notebook:** Performs feature extraction, matching, image degradation, homography estimation and metric calculation.

**Results-analysis notebook:** Loads the saved experimental results, calculates aggregate metrics, performs comparisons and generates visualizations.

The full HPatches dataset and pretrained XFeat checkpoint may need to be downloaded separately.

### Running the Project

1. Clone or download this repository.
2. Install the required Python dependencies.
3. Download and extract the HPatches dataset.
4. Obtain the official XFeat implementation and pretrained weights.
5. Configure the dataset, repository and checkpoint paths.
6. Execute the experiment notebook.
7. Execute the analysis notebook using the generated result files.

Google Colab with GPU acceleration is recommended for the XFeat experiments.

Refer to the notebook instructions for the exact execution sequence and configuration.

## 10. Limitations

- The evaluation uses a specific HPatches dataset and does not establish performance across every possible image domain.
- The results depend on the selected feature extraction, matching and homography-estimation configurations.
- The combined degradation conditions change several image properties simultaneously, so their individual effects cannot be isolated.
- Runtime comparisons require care because execution environments and hardware affect measured speed.
- The experiments evaluate a pretrained XFeat model without additional training or fine-tuning.
- Condition-level averages should not be interpreted as pooled image-level measurements or as evidence of statistical significance.

## 11. Conclusion

This study provides a controlled comparison of XFeat, SIFT and ORB for homography estimation under 24 image degradation conditions.

Across the evaluated conditions, XFeat achieves the strongest aggregate MHA performance, retains more of its clean-baseline accuracy, and produces more matches and inliers on average.

Its advantage is particularly pronounced under strong blur and combined degradation. Nevertheless, all methods experience performance changes under challenging image conditions, and the results remain specific to the HPatches benchmark and experimental configuration.

The findings support the effectiveness of pretrained XFeat for the evaluated image matching and homography estimation tasks.

## 12. Repository Structure

```text
xfeat-robustness-study/
│
├── notebooks/
│   ├── Experiment notebooks
│   └── Results analysis notebook
│
├── results/
│   ├── CSV summaries
│   └── figures/
│
├── presentation/
│
├── data/
│
├── README.md
└── ...
```

Actual directory contents may vary with the repository version.

## 13. References

1. Potje, G., Cadar, F., Araujo, A., Martins, R., and Nascimento, E. (2024). *XFeat: Accelerated Features for Lightweight Image Matching*. Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR).

   https://arxiv.org/abs/2404.19174

2. Balntas, V., Lenc, K., Vedaldi, A., and Mikolajczyk, K. (2017). *HPatches: A Benchmark and Evaluation of Handcrafted and Learned Local Descriptors*. Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition (CVPR).

   https://github.com/hpatches/hpatches-dataset

3. Lowe, D. G. (2004). *Distinctive Image Features from Scale-Invariant Keypoints*. International Journal of Computer Vision, 60, 91–110.

4. Rublee, E., Rabaud, V., Konolige, K., and Bradski, G. (2011). *ORB: An Efficient Alternative to SIFT or SURF*. Proceedings of the IEEE International Conference on Computer Vision (ICCV).

## Author

**Haseeb Khan / 539657** and **Masood Khan / 537713**

M.S. Artificial Intelligence  
National University of Sciences and Technology (NUST), SEECS

**Project:** XFeat Robustness Study

**GitHub:** https://github.com/CreatiPly/xfeat-robustness-study
