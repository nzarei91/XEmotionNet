# XEmotionNet: Explainable Multimodal Emotion Recognition with Adaptive Fusion and Interpretability Feedback

This repository contains the implementation for the paper **"XEmotionNet: Explainable Multimodal Emotion Recognition with Adaptive Fusion and Interpretability Feedback."** The code is provided in a single notebook, `XEmotionNet.ipynb`, which covers data preprocessing, unimodal and multimodal modeling, quantitative evaluation, explainability analysis, and figure/table generation for the reported experiments.

## Repository Contents

- `XEmotionNet.ipynb`  
  Main notebook for preprocessing, training, evaluation, ablation analysis, and explainability visualization.

## Overview

XEmotionNet is an explainability-first multimodal emotion recognition framework designed to combine **speech** and **text** for emotion classification while keeping the prediction process interpretable. The framework uses modality-specific encoders, multimodal fusion through cross-attention or reliability-aware gating, and SHAP-based explanation analysis to identify which text tokens and speech segments contribute most to the final emotion prediction. According to the paper, the model is evaluated on the IEMOCAP benchmark under a speaker-independent setting and reports both classification performance and explanation-oriented analysis. fileciteturn0file0L90-L104 fileciteturn0file0L181-L200

## Main Functionalities

The notebook includes the following main components:

1. **Text preprocessing** for IEMOCAP transcripts.
2. **Audio preprocessing** and acoustic feature extraction.
3. **Optional video and motion-capture preprocessing** utilities included in the notebook pipeline.
4. **BERT-based text modeling** and text feature extraction.
5. **MLP-based unimodal baselines** for text, audio, and video.
6. **Multimodal fusion utilities**, including reliability-aware gating and cross-modal combination.
7. **Explainability analysis**, including modality-level contribution analysis and SHAP-style visualization support.
8. **Generation of figures and LaTeX-ready tables** for the manuscript.

## Dataset

The experiments in the paper are based on the **IEMOCAP** dataset. The reported study focuses on the four core emotion classes: **ang**, **hap**, **neu**, and **sad**, following the common 4-class IEMOCAP protocol used for consistent comparison. fileciteturn0file0L275-L288

Please make sure that the IEMOCAP dataset is available locally before running the notebook. Because IEMOCAP is not redistributed here, users should obtain access through the official dataset source and prepare the directory structure accordingly.

## Environment and Requirements

The paper states that the implementation uses **PyTorch/TensorFlow** on **NVIDIA RTX GPUs**, with batch sizes ranging from **16 to 32** and task-dependent learning rates for text and speech modules. fileciteturn0file0L290-L299

The notebook relies on common Python libraries for multimodal learning and analysis, including:

- Python 3.x
- Jupyter Notebook
- PyTorch
- Transformers
- NumPy
- scikit-learn
- librosa
- matplotlib
- pandas

Depending on the local setup, additional packages may be required for audio/video processing.

## Running the Code

Open the notebook and run the cells in order:

```bash
jupyter notebook XEmotionNet.ipynb
```

The notebook is organized as a step-by-step pipeline, starting from imports and preprocessing, followed by training, evaluation, explainability analysis, and output generation.

## Outputs

The notebook is designed to produce outputs that support the manuscript, including:

- classification reports,
- validation metrics,
- unimodal and multimodal comparisons,
- explainability-related plots,
- modality contribution analysis,
- ablation results,
- and LaTeX-ready table content for the paper.

The paper reports that XEmotionNet is intended to provide not only predictive performance, but also interpretable multimodal explanations through token-level attribution and speech saliency analysis. fileciteturn0file0L10-L23

## Notes

- The notebook contains several experimental and manuscript-support blocks, so some cells are intended for analysis, plotting, or LaTeX table generation rather than end-to-end training only.
- Some paths in the notebook may need to be updated to match the user’s local or HPC environment.
- Optional components related to additional modalities are included in the notebook, but the main paper emphasizes the bimodal **speech + text** setting. fileciteturn0file0L181-L200

## Citation

If you use this code, please cite the corresponding paper.

```bibtex
@inproceedings{xemotionnet,
  title={XEmotionNet: Explainable Multimodal Emotion Recognition with Adaptive Fusion and Interpretability Feedback},
  author={Anonymous Author(s)},
  booktitle={Anonymous Venue},
  year={2026}
}
```

## Contact

For questions regarding the implementation, experiments, or paper details, please contact the author.
