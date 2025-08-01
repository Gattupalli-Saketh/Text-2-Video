# 🎥 Text-to-Video Generation with Stable Diffusion

> Generate short videos from text prompts using **Hugging Face Diffusers** & **PyTorch** 🚀

[![Python](https://img.shields.io/badge/Python-3.9%2B-blue)](https://www.python.org/)
[![Diffusers](https://img.shields.io/badge/Diffusers-HuggingFace-orange)](https://huggingface.co/docs/diffusers)
[![Colab](https://img.shields.io/badge/Run%20on-Google%20Colab-green)](https://colab.research.google.com/)

---

## ✨ Features
- 🖼 **Text-to-Video**: Generate animated clips from simple text prompts  
- ⚡ **GPU Acceleration**: Runs on CUDA for fast inference  
- 🎯 **Customizable**: Change prompts & FPS to suit your needs  
- 📦 **Easy to Use**: Minimal setup, ready to run in Google Colab  

---

## 📦 Installation

Install the required packages:

```bash
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121
pip install diffusers transformers accelerate safetensors
pip install imageio pillow
