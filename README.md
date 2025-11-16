# EEG-Based Depression Detection Using Feature Extraction and Deep Learning

This project implements an automated system for **detecting depression using EEG (Electroencephalogram) signals**. The pipeline includes **preprocessing**, **feature extraction**, and **classification** using both machine learning and deep learning models. The system achieves a final accuracy of **98%**, demonstrating the effectiveness of EEG-based mental health assessment.

## Project Overview

The complete workflow consists of:

* EEG data preprocessing
* Feature extraction during preprocessing
* Training models such as **XGBoost** and **CNN-LSTM**
* Performance evaluation

## Dataset

The project uses the **MODMA EEG dataset**, containing data of 53 subjects:

* 128-channel Event-Related Potential recordings
* 24 Major Depressive Disorder subjects and 29 Healthy Control subjects
* Age range : 16-52 years old
* Includes: 1) demographic data, 2) psychological assessments

* Download Link: https://modma.lzu.edu.cn/data/application/#data_1

## Methodology

### Preprocessing

* Band-pass filtering
* Artifact removal
* Segmentation
* Normalization

### Feature Extraction

Extracted during preprocessing:

* Statistical features
* Time-frequency features
* Energy-based metrics

### Models

* **XGBoost**: Uses extracted features for high-accuracy classification
* **CNN-LSTM**: Learns spatial and temporal EEG patterns

## Performance

The best-performing model is XgBoost and from which achieved:

* **98% accuracy**

## Project Structure

```
├── Notebooks/
│   ├── Preprocessing/
│       └──preprocess_MODMA.ipynb
│   ├── processed/
│   ├── CNN-LSTM_model.ipynb
│   └── XgBoost_model.ipynb
├── results/
└── README.md
```


## How to Run

### Preprocess EEG data

```
python Preprocessing/preprocess_MODMA.ipynb
```

### Train XGBoost

```
python models/XgBoost_model.ipynb
```

### Train CNN-LSTM

```
python models/CNN-LSTM_model.ipynb
```


## Acknowledgments

This work is based on the open source MODMA EEG dataset.
