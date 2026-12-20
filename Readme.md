
# 🧠 Brain Tumor Classification Using CNN

<h3 align="center">🔬 Deep Learning for Medical Image Analysis</h3>

<p align="center">
&#x20; <b>Detecting Brain Tumors from MRI Images using PyTorch, CNNs & Optuna</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/PyTorch-Deep%20Learning-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" />
  <img src="https://img.shields.io/badge/Optuna-Hyperparameter%20Tuning-6A5ACD?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Hugging%20Face-Dataset-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" />
  <img src="https://img.shields.io/badge/Task-Binary%20Classification-20B2AA?style=for-the-badge" />
</p>

---

## 🌟 About The Project

This project focuses on **Brain Tumor Classification from MRI Images** using Deep Learning and Convolutional Neural Networks (CNNs).

The goal is to classify brain MRI scans into two categories:

- 🧠 **Brain Tumor**
- 💚 **Healthy**

The project explores two experimental approaches:

| Experiment       | Description                                                                  |
| ---------------- | ---------------------------------------------------------------------------- |
| 🔹 Baseline CNN  | Training and evaluating a conventional CNN architecture.                     |
| 🔹 Optimized CNN | Building a configurable CNN and optimizing its hyperparameters using Optuna. |

The optimization process investigates how different architectural and training configurations influence model performance.

---

## 🎯 Project Objectives

- Build a CNN-based MRI classification model.
- Apply image preprocessing and data augmentation.
- Experiment with different CNN architectures.
- Explore the impact of hyperparameter selection.
- Optimize model performance using Optuna.
- Evaluate the selected model using multiple classification metrics.
- Compare experimental configurations and document the findings.

---

## 📂 Dataset

**Dataset:** Brain Tumor Dataset

**Hosted on:** Hugging Face

<p align="center">
  <a href="https://huggingface.co/datasets/nadammdouh/Brain_Tumor_Dataset">
    <img src="https://img.shields.io/badge/Explore%20Dataset-Hugging%20Face-yellow?style=for-the-badge&logo=huggingface" alt="Explore Dataset on Hugging Face" />
  </a>
</p>

🔗 [Open Dataset Repository](https://huggingface.co/datasets/nadammdouh/Brain_Tumor_Dataset)

### 🏷️ Classification Classes

| Class          | Description                         |
| -------------- | ----------------------------------- |
| 🧠 Brain Tumor | MRI images containing brain tumors. |
| 💚 Healthy     | MRI images without brain tumors.    |

### 📊 Optimization Dataset Distribution

| Dataset Split |    Images |
| ------------- | --------: |
| Training      |     3,220 |
| Validation    |       690 |
| Testing       |       690 |
| **Total**     | **4,600** |

---

## 🔄 Project Workflow

<p align="center">
  <img src="https://img.shields.io/badge/01-Dataset%20Loading-4285F4?style=for-the-badge" />
  <img src="https://img.shields.io/badge/02-Preprocessing-0EA5E9?style=for-the-badge" />
  <img src="https://img.shields.io/badge/03-CNN%20Training-8B5CF6?style=for-the-badge" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/04-Optuna%20Optimization-F59E0B?style=for-the-badge" />
  <img src="https://img.shields.io/badge/05-Model%20Evaluation-10B981?style=for-the-badge" />
</p>

**Complete Pipeline:**

```text
                MRI Dataset
                     |
                     ▼
             Data Exploration
                     |
                     ▼
              Preprocessing
                     |
                     ▼
          Train / Validation / Test
                     |
             ┌───────┴───────┐
             ▼               ▼
         Baseline CNN     Custom CNN
             |               |
             ▼               ▼
       Model Training   Optuna Search
             |               |
             ▼               ▼
       Evaluation       Best Configuration
             |               |
             └───────┬───────┘
                     ▼
              Model Evaluation
```

---

## 📓 Project Notebooks

The project is organized into two main notebooks.

### 1️⃣ Baseline CNN

**Notebook:** `Brain_Tumor_CNN_Train_Val_Test_Baseline.ipynb`

Main steps:

- Dataset loading and exploration.
- Duplicate image detection and removal.
- Image preprocessing and augmentation.
- CNN architecture implementation.
- Model training and validation.
- Best checkpoint selection.
- Test set evaluation.
- Classification report and confusion matrix.

### 2️⃣ Optuna CNN Optimization

**Notebook:** `Brain_Tumor_CNN_Optuna_Optimization.ipynb`

Main steps:

- Dataset loading and splitting.
- Configurable CNN architecture.
- Hyperparameter search space definition.
- Optuna optimization.
- Early stopping and trial pruning.
- Best trial selection.
- Checkpoint saving.
- Test set evaluation.
- Experimental results export.

---

## ⚙️ Hyperparameter Optimization

Optuna was used to explore different configurations and maximize:

**🎯 Objective: Validation Macro F1-score**

### 🔍 Search Space

| Category           | Parameters Explored                                             |
| ------------------ | --------------------------------------------------------------- |
| 🖼️ Input          | Image Size, RGB / Grayscale                                     |
| 🎨 Preprocessing   | Normalization, Augmentation, Rotation                           |
| 🏗️ Architecture   | Conv Blocks, Filters, Kernel Size, Stride                       |
| 🔧 CNN Layers      | Activation, Pooling, Normalization                              |
| 🧩 Classifier      | Flatten, GAP, Hidden Units, FC Layers                           |
| 🛡️ Regularization | Dropout, Weight Decay                                           |
| ⚡ Optimization     | Adam, AdamW, SGD, RMSprop, Adagrad                              |
| 📉 Scheduling      | StepLR, ExponentialLR, CosineAnnealingLR, OneCycleLR and others |
| 📦 Training        | Batch Size, Epochs, Gradient Clipping                           |
| 🎯 Loss            | Cross Entropy, Weighted Cross Entropy                           |

### 🧪 Optimization Setup

| Setting                 |               Value |
| ----------------------- | ------------------: |
| Optimization Framework  |              Optuna |
| Maximum Trials          |                  30 |
| Maximum Epochs          |                  35 |
| Early Stopping Patience |                   7 |
| Optimization Metric     | Validation Macro F1 |
| Sampler                 |                 TPE |
| Pruner                  |       Median Pruner |

### 📌 Trial Distribution

| Status               | Number |
| -------------------- | -----: |
| 🟢 Completed         |     12 |
| 🟡 Pruned            |     16 |
| 🔴 Failed            |      1 |
| 🔵 Running at export |      1 |
| **Total**            | **30** |

---



## 🏆 Experimental Results

The optimization experiment identified **Trial 28** as the highest-scoring completed trial.

### 📈 Top Performing Trials

<p align="center">
  <img src="./Assets/best%20validation%20results.png" width="95%" alt="Top validation results" />
</p>

### 🥇 Best Validation Performance

<p align="center">
  <img src="https://img.shields.io/badge/Validation%20Accuracy-98.26%25-16A34A?style=for-the-badge" alt="Validation Accuracy: 98.26%" />
  <img src="https://img.shields.io/badge/Validation%20Macro%20F1-98.25%25-2563EB?style=for-the-badge" alt="Validation Macro F1: 98.25%" />
</p>

| Metric | Best Result |
| -------------------------- | ------------: |
| Validation Accuracy | **98.26%** |
| Validation Macro Precision | 98.15% |
| Validation Macro Recall | 98.41% |
| Validation Macro F1 | **98.25%** |
| Best Epoch | 19 |
| Trial Duration | 413.6 seconds |

             | 413.6 seconds |

---



## 📊 Hyperparameter Insights

The following charts summarize the mean validation Macro F1 across the 12 completed trials.

<p align="center">   <img src="./Assets/hyperparameters%20tuning.png" width="100%" alt="Hyperparameter experiment insights" /> </p>

### 💡 Key Observations

| Hyperparameter  | Strongest Observed Option | Mean Macro F1 |
| --------------- | ------------------------- | ------------: |
| Color Mode      | Grayscale                 |         98.0% |
| Normalization   | BatchNorm                 |         97.3% |
| Classifier Head | GAP                       |         94.6% |
| Loss Function   | Weighted Cross Entropy    |         97.5% |

**What do these results suggest?**

- 🩶 Grayscale configurations achieved a higher average score than RGB configurations.
- ⚖️ Batch Normalization showed strong performance.
- 🧩 GAP performed better on average than Flatten in the completed trials.
- 🎯 Weighted Cross Entropy showed a higher average score than standard Cross Entropy.

> ⚠️ These are descriptive observations, not controlled one-factor experiments. Optuna changes multiple hyperparameters together, so the results do not establish individual causal effects.


---

## 🥇 Best Model Configuration

<p align="center">   <img src="./Assets/best%20configration.png" width="100%" alt="Best CNN configuration and key takeaways" /> </p>

### ⚙️ Selected Configuration — Trial 28

| Parameter           | Selected Value             |
| ------------------- | -------------------------- |
| Image Size          | 160 × 160                  |
| Color Mode          | Grayscale                  |
| Normalization       | Dataset-specific           |
| Augmentation        | Horizontal + Vertical Flip |
| Rotation            | 15°                        |
| Conv Blocks         | 5                          |
| Base Filters        | 64                         |
| Kernel Size         | 5                          |
| Stride              | 2                          |
| Pooling             | Average Pooling            |
| Activation          | Leaky ReLU                 |
| Normalization Layer | BatchNorm                  |
| Classifier Head     | GAP                        |
| Hidden Units        | 256                        |
| Optimizer           | SGD                        |
| Learning Rate       | 0.000699                   |
| Scheduler           | Cosine Annealing           |
| Batch Size          | 16                         |
| Loss Function       | Weighted Cross Entropy     |

---


## 🧪 Optimized Model — Test Evaluation

After selecting the best configuration using validation performance, the optimized model was evaluated on its held-out test set.

<p align="center">   <img src="./Assets/test_accuracy_context.png" width="95%" alt="Optimized model test accuracy and evaluation results" /> </p>

| Metric          | Test Result |
| :-------------- | ----------: |
| Accuracy        |  **98.70%** |
| Macro Precision |      98.60% |
| Macro Recall    |      98.81% |
| Macro F1-score  |  **98.69%** |
| ROC-AUC         |      99.95% |
| Test Images     |         690 |

---



## 🛠️ Technologies & Tools

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Torchvision](https://img.shields.io/badge/Torchvision-FF6F00?style=for-the-badge&logo=pytorch&logoColor=white)
![Optuna](https://img.shields.io/badge/Optuna-6A5ACD?style=for-the-badge&logoColor=white)

![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white)

![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)

| Technology | Role |
|---|---|
| Python | Main programming language |
| PyTorch | CNN implementation and training |
| Torchvision | Image transformations and loading |
| Optuna | Hyperparameter optimization |
| Scikit-learn | Classification metrics |
| NumPy | Numerical operations |
| Pandas | Data processing and experiment results |
| Matplotlib | Visualization |
| Hugging Face | Dataset hosting |
| Google Colab | GPU-based training |


---

## 🚀 Installation & Usage

### 1. Clone the Repository

```bash
git clone https://github.com/nadammdouh/DL-Project-Brain_Tumor_Detection.git
cd DL-Project-Brain_Tumor_Detection
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Open the Notebooks

Open the notebooks using Google Colab or Jupyter Notebook.

Recommended execution order:

1. Run the Baseline CNN notebook.
2. Run the Optuna Optimization notebook.

The notebooks retrieve the dataset from Hugging Face.

---

## 👥 Team Members

<p align="center"> <b>Developed Collaboratively By : </b> </p>

|  # | Team Member             |
| -: | ----------------------- |
| 01 | Ahmed Amin Bishr        |
| 02 | Fatma Taeb              |
| 03 | Khaled Ayman            |
| 04 | Mohamed Mazhar          |
| 05 | Nada Mohamed Mamdouh    |
| 06 | Yassmeen Hossam El-Etreby |

---



## ✨ Conclusion

This project explores the application of Convolutional Neural Networks to brain MRI classification.

Through baseline experimentation and Optuna-based hyperparameter optimization, the selected Custom CNN achieved:

- 🏆 **98.25% Validation Macro F1**
- 🎯 **98.69% Test Macro F1**
- 📈 **98.70% Test Accuracy**

The results demonstrate promising performance on the evaluated dataset.


---

<p align="center">
&#x20; <b> Deep Learning | CNN </b>
</p>
<p align="center">
&#x20; 💡 Feel free to explore, use, and contribute to this project!
</p>


<p align="center">
&#x20; ⭐ If you find this project interesting, consider giving it a star!
</p>
