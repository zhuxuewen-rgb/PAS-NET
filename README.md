# PAS-Net: Physics-Informed Adaptive-Scale Deep Operator Network

This repository contains the official implementation of **PAS-Net**, a *Physics-Informed Adaptive-Scale Deep Operator Network* designed for learning nonlinear and singularly perturbed PDE operators with localized, stiff, and multiscale behavior.

PAS-Net introduces an adaptive-scale coordinate embedding that improves the representation of high-gradient and multiscale features, while enhancing convergence through better Neural Tangent Kernel (NTK) conditioning. Details of the method, analysis, and experiments are presented in the accompanying preprint.

---

## 📘 Reference


---

## ✨ Key Features

- Adaptive-scale embeddings for multiscale PDE learning  
- Physics-informed operator learning using PDE residual losses  
- Improved NTK conditioning → faster convergence under similar training cost  
- Benchmarks included:
  - 1D viscous Burgers’ equation  
  - 1D diffusion–reaction equation  
  - 2D Eikonal equation  
- Consistently outperforms DeepONet and PI-DeepONet

---

## 📁 Repository Structure
```txt
PAS-Net/
├── Burgers/                                # 1D viscous Burgers' equation
│   ├── PAS_Net_Burger.ipynb                # PAS-Net implementation
│   ├── PI_DeepONet_Burger.ipynb            # PI-DeepONet baseline
│   ├── Checkpoints/                        # Model checkpoints for Burgers
│   └── Data/                               # Burgers equation dataset
│
├── Diffusion-reaction/                     # 1D diffusion-reaction equation
│   ├── PAS_Net_DR.ipynb                    # PAS-Net implementation
│   ├── PI_DeepONet_DR.ipynb                # PI-DeepONet baseline
│   └── Checkpoints/                        # Model checkpoints for diffusion-reaction
│
├── Eikonal/                                # 2D Eikonal equation
│   ├── PAS_Net_Eikonal_circle.ipynb        # PAS-Net implementation
│   ├── PI_DeepONet_Eikonal_circle.ipynb    # PI-DeepONet baseline
│   ├── Checkpoints/                        # Model checkpoints for Eikonal
│   └── Data/                               # Eikonal equation dataset
│
├── .gitattributes                          # Git LFS configuration
├── environment.yml                         # Conda environment setup
├── requirements.txt                        # Python dependencies
└── README.md                               # Project documentation

