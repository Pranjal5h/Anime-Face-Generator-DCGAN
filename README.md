# 🎨 Anime Face Generator using DCGAN

A Deep Learning project that generates anime-style faces using a **Deep Convolutional Generative Adversarial Network (DCGAN)**.

This project explores Generative AI by training a GAN model to generate synthetic anime face images that resemble the patterns and visual features learned from the training dataset.

---

## 📌 Project Overview

The Anime Face Generator uses a DCGAN architecture consisting of two neural networks:

- **Generator:** Generates synthetic anime face images from random noise.
- **Discriminator:** Distinguishes between real anime images and AI-generated images.

Both networks compete during training, helping the generator gradually improve the quality of generated anime faces.

## 🛠️ Technologies Used

- Python
- TensorFlow / Keras
- Deep Learning
- Generative Adversarial Networks (GAN)
- DCGAN
- NumPy
- Matplotlib
- Jupyter Notebook

## 🧠 Model Architecture

The project implements a Deep Convolutional Generative Adversarial Network (DCGAN).

### 1. Generator
- Takes random noise as input.
- Uses neural network layers to generate synthetic images.
- Learns to produce anime-style faces.

### 2. Discriminator
- Takes real and generated images as input.
- Learns to classify images as real or fake.
- Helps improve the generator through adversarial training.

## 📂 Project Structure

```text
Anime_face_generator/
│
├── data/
│
├── dcgan_output/
│   ├── new_faces/
│   ├── training_history.csv
│   └── training_loss.png
│
├── generated_images/
│   ├── epoch_001.png
│   ├── epoch_002.png
│   └── ...
│
├── .gitignore
│
├── Anime_Face_Generator_Corrected.ipynb
│
├── anime_generator.keras
│
└── README.md
```

## ⚙️ Installation and Setup

### Step 1: Clone the repository

```bash
git clone https://github.com/Pranjal5h/Anime-Face-Generator-DCGAN.git
```

### Step 2: Navigate to the project directory

```bash
cd Anime-Face-Generator-DCGAN
```

### Step 3: Install dependencies

Install the libraries required by the notebook:

```bash
pip install tensorflow numpy matplotlib pandas pillow jupyter
```

### Step 4: Run the Jupyter Notebook

```bash
jupyter notebook
```

Open:

`Anime_Face_Generator_Corrected.ipynb`

Run the notebook cells to explore the implementation and training process.

## 🎯 Trained Model

The trained model is saved in Keras format:

`anime_generator.keras`

It can be used for generating anime-style face images without training the model again, provided the required preprocessing and generator architecture are available.

## 📊 Training Results

The DCGAN model was trained over multiple epochs to learn the visual patterns and features of anime faces. During training, the Generator progressively learned to produce realistic anime-style faces, while the Discriminator learned to distinguish between real and generated images.

### 📈 Training Loss Visualization

The following graph shows the Generator and Discriminator loss during the training process.

\<p align="center">   \<img src="dcgan_output/training_loss.png" width="700" alt="DCGAN Training Loss Graph"> \</p>

---

## 🎨 Generated Anime Faces Across Training Epochs

The following results demonstrate the image generation process at different stages of DCGAN training.

### 🔹 Epoch 1 – Initial Generation

\<p align="center">
&#x20; \<img src="generated_images/epoch_001.png" width="500" alt="Anime faces generated at Epoch 1">
\</p>

### 🔹 Epoch 5 – Intermediate Generation

\<p align="center">   \<img src="generated_images/epoch_005.png" width="500" alt="Anime faces generated at Epoch 5"> \</p>

### 🔹 Epoch 10 – Later Generation

\<p align="center">
&#x20; \<img src="generated_images/epoch_010.png" width="500" alt="Anime faces generated at Epoch 10">
\</p>

---

## ✨ Newly Generated Anime Faces

After training, the Generator can produce new anime-style faces using random noise as input.

These images demonstrate the model's ability to generate different anime face variations based on the patterns learned during training.

\<p align="center">
&#x20; \<img src="dcgan_output/new_faces/1796554490044409100/grid.png" width="650" alt="Newly Generated Anime Faces">
\</p>

---

## 📌 Results Summary

- Implemented a Deep Convolutional Generative Adversarial Network (DCGAN).
- Trained Generator and Discriminator networks adversarially.
- Generated anime-style face images across multiple training epochs.
- Saved training loss visualization.
- Generated new anime faces using the trained Generator.
- Saved the trained model in Keras format.


## 🚀 Future Improvements

- Improve generated image quality.
- Experiment with different DCGAN architectures.
- Optimize training performance.
- Explore higher-resolution anime face generation.
- Experiment with different GAN architectures.

## 👩‍💻 Author

**Pranjal Sharma**

GitHub: [@Pranjal5h](https://github.com/Pranjal5h)

## ⭐ Acknowledgement

This project was developed as a practical exploration of Deep Learning, Generative Adversarial Networks, and AI-based image generation.

If you find this project interesting, consider giving it a ⭐ on GitHub!