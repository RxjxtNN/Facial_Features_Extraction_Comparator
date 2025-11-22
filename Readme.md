# FER-2013 Model Comparison

This project started as a **personal experiment** to check how different feature extraction + model combinations perform on the **FER-2013 facial expression dataset**.  
I’ve always seen deep learning benchmarks, but I wanted to compare them head-to-head with **classical ML approaches** like SVM, PCA, and LDA — all in one place.  

---

## Motivation
The main question I wanted to answer was:  
*Are hand-crafted features (like HOG, LBP, Gabor) still useful compared to CNNs and ResNet?*  
(and also this is a huge learning experience for me to experiment with some of the best known feature extraction algorithms/methedologies for expression classification)
I didn’t expect to beat SOTA, but I wanted a **fair comparison under the same setup**.  

---

## Features
What I tried out:
- **Classical Feature Extraction**: HOG, LBP, SIFT, Gabor filters  
- **Classical ML Models**:  
  - HOG + SVM  
  - PCA (Eigenfaces) + SVM  
  - LDA (Fisherfaces) + SVM  
- **Deep Learning Models**:  
  - Baseline CNN  
  - CNNs with HOG, LBP, SIFT, Gabor pre-features  
  - ResNet50V2   

Also added:
- **Comparisons & Visualizations**:  
  - Accuracy bar charts  
  - Confusion matrices  
  - t-SNE feature plots  
  - Training vs validation curves  

---

## Why Caching?
When I first started running the models, **loading and processing FER-2013 every single time was painful**.  
- HOG & LBP took forever to compute  
- I kept re-running cells in Colab and wasting time  
- Debugging was a nightmare because I had to reload everything again  

So, I added caching (`.npz` files) for intermediate features. Now I can just load them instantly instead of recomputing.  
This was honestly one of the most practical parts of the project — saved me hours of waiting.  

---

## Results (Quick Peek)

| Model        | Accuracy (Test Set) |
|--------------|---------------------|
| Baseline CNN | ~0.56 |
| Gabor-CNN    | ~0.55 |
| HOG-CNN      | ~0.52 |
| SIFT-CNN     | ~0.49 |
| HOG-SVM      | ~0.44 |
| ResNet50V2   | ~0.43 |
| PCA-SVM      | ~0.37 |
| LDA-SVM      | ~0.36 |

The CNNs generally outperform classical methods, but not by as much as I expected. ResNet didn’t dominate either, which was interesting.  

---

## Installation
Clone the repo and install dependencies:

```bash
git clone https://github.com/RxjxtNN/Facial_Features_Extraction_Comparator.git
cd Facial_Features_Extraction_Comparator
pip install -r requirements.txt

The project uses the FER-2013 dataset.
Unzip it into:

/Datasets/FER_2013/train
/Datasets/FER_2013/test

Run everything in one go:

python fer2013_comparison.py

Warning: Running all models (especially with caching disabled) will take a lot of time. If you’re just experimenting, try the baseline CNN or HOG-SVM first.

Notes & Lessons Learned:

->Caching saved my sanity — highly recommend it if you’re using FER-2013.

->SIFT features looked cool visually but didn’t give great accuracy.


This repo isn’t meant to give you the best FER-2013 accuracy — it’s more like a lab notebook of different approaches for the facial expression recognition task.