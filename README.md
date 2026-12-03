# Predicting Working Memory Performance Through Brain Connectivity

**Machine Learning Course (SBEG381) | Biomedical Engineering, Cairo University**

## Overview

This project investigates the relationship between functional brain connectivity and cognitive processing speed. Using task-fMRI data from the Human Connectome Project (HCP), we developed a regression pipeline to estimate individual reaction times during the 2-back working-memory task.

The approach combines Elastic Net regression with Recursive Feature Elimination (RFE), allowing us to evaluate predictive performance while identifying connectivity patterns associated with differences in reaction time.

## Project Highlights

- Aggregated signals from 360 cortical regions into 12 functional networks.
- Extracted 78 pairwise functional connectivity features for each participant.
- Implemented Elastic Net regression with RFE for feature selection.
- Used nested cross-validation for model selection and evaluation.
- Explored model interpretability through feature rankings, connectivity matrices, and cortical visualizations.
- Achieved a test-set correlation of **r ≈ 0.21** and an **R² of 0.045**.

## Data and Preprocessing

The analysis uses a curated subset of the HCP S1200 dataset provided through Neuromatch Academy.

- 100 participants performing the HCP N-back working-memory task.
- Two acquisition runs per participant (LR and RL).
- 360 cortical regions defined by the Glasser atlas.
- Preprocessed and parcellated fMRI time series.

Raw dataset files are not included in this repository due to HCP data-use restrictions. They must be obtained separately through the NMA/HCP sources.

## Modeling Pipeline

### 1. Functional Connectivity Extraction

Regional time series were grouped into 12 functional networks. Their mean signals were used to calculate pairwise Pearson correlations, producing 78 connectivity features per run. Features from both runs were subsequently averaged for each participant.

### 2. Target Variable

The prediction target was each participant's mean reaction time on correct 2-back trials, averaged across the two runs.

### 3. Data Preparation

The dataset was divided into training (80%) and testing (20%) subsets. Standardization parameters were estimated exclusively from the training data to prevent information leakage.

### 4. Regression and Feature Selection

Elastic Net was selected to account for correlations among connectivity features while combining L1 and L2 regularization. RFE was incorporated to iteratively remove less informative features based on their regression coefficients.

### 5. Hyperparameter Optimization

Nested cross-validation was used to evaluate model configurations. The inner loop explored:

- Regularization strength (α): 0.1, 1, 10
- L1 ratio: 0.1, 0.5, 0.9
- Number of retained features: 10, 20, 40

## Model Evaluation

| Evaluation Metric | Test Result |
|---|---:|
| Pearson correlation | ≈ 0.21 |
| R² score | 0.0452 |
| Mean Absolute Error | 92.56 ms |
| Root Mean Squared Error | 111.13 ms |

The model captured a modest proportion of individual reaction-time variability, highlighting the challenges of predicting behavioral measures from functional neuroimaging data.

## Interpreting Connectivity Patterns

The selected features revealed several connectivity relationships associated with predicted reaction time:

- **Language–Visual1:** strongest negative coefficient (β = −2.101), associated with faster responses.
- **Language–Somatomotor:** strongest positive coefficient (β = +1.525), associated with slower responses.
- **Auditory–Somatomotor:** β = +1.368.
- **Cingulo-Opercular–Orbito-Affective:** β = +1.357.

To examine these patterns spatially, model coefficients were mapped onto network-level heatmaps, 2D connectomes, and 3D cortical surface projections. Prefrontal and posterior cingulate regions were among the prominent areas in the resulting visualizations.

## Repository Setup

1. Clone this repository.
2. Install the required Python packages:

   ```bash
   pip install numpy scipy pandas scikit-learn matplotlib seaborn nilearn
   ```

3. Obtain the curated HCP task-fMRI dataset from the NMA/HCP sources.
4. Update the dataset directory in the notebook.
5. Execute the notebook sequentially.

Refer to the notebook's import cells for any additional dependencies.

## Limitations and Potential Extensions

The relatively small cohort limits the reliability and generalizability of the performance estimates. Furthermore, reaction time is influenced by several factors beyond functional connectivity, including attention and motor variability.

Possible extensions include incorporating structural connectivity from diffusion MRI, investigating graph neural network architectures, and expanding the analysis to a larger HCP cohort.

## References

1. Finn et al., "Functional connectome fingerprinting," *Nature Neuroscience*, 2015.
2. Rosenberg et al., "A neuromarker of sustained attention from whole-brain functional connectivity," *Nature Neuroscience*, 2016.
3. Avery et al., "Distributed patterns of functional connectivity predict working memory performance," *Journal of Cognitive Neuroscience*, 2020.
4. Shen et al., "Using connectome-based predictive modeling to predict individual behavior from brain connectivity," *Nature Protocols*, 2017.
5. Poldrack et al., "Establishing best practices for evidence for prediction," *JAMA Psychiatry*, 2020.
6. Sui et al., "Neuroimaging-based individualized prediction of cognition and behavior," *Biological Psychiatry*, 2020.