# Depth Estimation from SPAD Images  
## EE5178: Modern Computer Vision
### DA24M006 GAURAV KUMAR

![3D Depth Visualization](./3d_depth_visualization.png)  

## 📌 Project Overview  
This project focuses on **depth map prediction from Single-Photon Avalanche Diode (SPAD) images**, which are inherently **binary, noisy, and sparse**. Unlike conventional RGB images, SPAD captures photon arrivals at an extremely fine temporal resolution, enabling imaging in **low-light, high-dynamic range, and high-motion conditions**.  

The work was developed as part of the **SPAD Image Depth Estimation Challenge** and the **EE5178 Course Competition**.  

---

## 🚀 Key Challenges  
- Binary image format lacking conventional features  
- High noise levels in SPAD data  
- Sparse and discontinuous spatial information  
- Varying lighting conditions  
- Preserving edges under noisy conditions  

---

## 🧠 Approach  

### 1. Baseline Methods  
- **CNN Encoder–Decoder** (simple baseline)  
- **U-Net** with skip connections  
- **U-Net + Preprocessing** (denoising and filtering)  

### 2. Enhanced Architectures  
- **Attention U-Net** (channel + spatial attention)  
- **Residual U-Net** (better gradient flow)  
- **Enhanced U-Net (Best Model)**:  
  - Encoder: 4 down-sampling blocks with residual connections + attention  
  - Bridge: Dilated convolutions (rates 2 & 4) for larger receptive field  
  - Decoder: 4 up-sampling blocks with skip connections  
  - Attention + Residual blocks throughout  

### 3. Data Processing  
- CLAHE (Contrast Limited Adaptive Histogram Equalization)  
- Non-local means denoising  
- Bilateral filtering for edge preservation  

### 4. Training Strategy  
- Data augmentation: flips, rotations, brightness/contrast adjustments  
- **Custom edge-aware loss function** (better detail recovery than RMSE)  
- Focal loss component for difficult regions  
- Batch size: **32**, Learning rate: **0.0005**, Epochs: **10**  

---

## 📊 Results  

### Quantitative Performance  
- **Validation RMSE:** `0.19041`  
- **Kaggle Leaderboard:**  
  - Best Public Rank: **21** (score 0.213)  
  - Best Private Rank: **15** (score 0.215)  
  - Final Submission: Public 0.238, Private 0.253  

### Visual Results  
| Visualization | Description |  
|---------------|-------------|  
| ![Training History](./enhanced_training_history.png) | Training & validation loss across epochs |  
| ![Validation Examples](./enhanced_validation_examples.png) | Predicted vs Ground Truth depth maps |  
| ![Error Distribution](./error_distribution.png) | Error distribution across validation set |  
| ![3D Depth](./3d_depth_visualization.png) | 3D reconstruction comparison |  

---

## 📂 Dataset  
Provided by the **SPAD Image Depth Estimation Challenge**:  
- **Training set:** ~6700 SPAD binary images + depth maps  
- **Validation set:** ~900 images  
- **Testing set:** ~900 images (for leaderboard submission)  
- Data format: Binary SPAD captures with synthetic noise under varying lighting conditions  

---

## ⚙️ Usage  

### 1. Clone the Repository  
```bash
git clone https://github.com/<your-repo>/spad-depth-estimation.git
cd spad-depth-estimation
```

### 2. Install Dependencies  
```bash
pip install -r requirements.txt
```

### 3. Training  
Run the training notebook:  
```bash
jupyter notebook mcv-spad-opt1.ipynb
```

### 4. Submission  
Use `imgs2csv.py` (provided in challenge) to convert predicted depth maps to CSV before uploading to Kaggle.  

---

## 📖 References  
- **Course Notes & Challenge Guidelines:**  
  - EE5178 Course Competition  
  - SPAD Image Depth Estimation Challenge  
- **Project Report:** DA24M006_SPAD_Depth_estimation.pdf  

--- 
