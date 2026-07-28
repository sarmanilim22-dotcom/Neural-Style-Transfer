#  Neural Style Transfer using TensorFlow Hub

Apply the artistic style of one image (such as a famous painting) to another image using **Neural Style Transfer**. This project uses Google's pre-trained TensorFlow Hub model to generate stylized images in just a few lines of code.

---

##  Project Overview

Neural Style Transfer is a Deep Learning technique that combines:

- **Content Image** → The image whose structure and objects are preserved.
- **Style Image** → The image whose artistic style (colors, textures, brush strokes) is applied.

The result is a new image that maintains the content while adopting the artistic appearance of the style image.

---

## Technologies Used

- Python
- TensorFlow
- TensorFlow Hub
- NumPy
- Pillow (PIL)
- Matplotlib
- Google Colab

---

##  Project Structure

```
Neural-Style-Transfer/
│
├── content.jpg
├── style.jpeg
├── stylized_output.jpg
├── Neural_Style_Transfer.ipynb
├── requirements.txt
└── README.md
```

---

##  Installation

Install the required libraries:

```bash
pip install tensorflow tensorflow_hub pillow matplotlib
```

---

##  How to Run

### Step 1
Clone the repository.

```bash
git clone https://github.com/your-username/Neural-Style-Transfer.git
```

### Step 2

Open the notebook in **Google Colab** or **Jupyter Notebook**.

### Step 3

Upload:

- `content.jpg`
- `style.jpeg`

### Step 4

Run all notebook cells.

### Step 5

The stylized image will be generated as:

```
stylized_output.jpg
```

---

##  Example

### Input

**Content Image**

- Your own photograph
- Landscape
- Building
- Portrait

**Style Image**

- Starry Night
- Water Lilies
- The Great Wave
- The Kiss
- Any artistic painting

### Output

A new image that combines the original content with the artistic style.

---

##  How It Works

1. Import required libraries.
2. Upload the content and style images.
3. Preprocess both images.
4. Load Google's pre-trained Neural Style Transfer model from TensorFlow Hub.
5. Apply style transfer.
6. Display the stylized image.
7. Save and download the generated image.

---

##  Concepts Learned

- Deep Learning
- Computer Vision
- Neural Style Transfer
- Image Preprocessing
- TensorFlow Hub
- Transfer Learning
- Image Visualization

---

##  Applications

- Digital Art
- Graphic Design
- Photo Editing
- AI Art Generation
- Mobile Applications
- Creative Content Creation

---

##  Limitations

- Small facial details may not always be preserved.
- Strong artistic styles can distort fine features.
- Higher-resolution images require more computation.
- Output quality depends on both the content and style images.

---

##  Future Improvements

- Use higher-resolution models.
- Support multiple artistic styles.
- Build a Streamlit web application.
- Add batch image processing.
- Deploy using Hugging Face Spaces.

---

##  Author

**Nilim Kumar Sarma**

B.Tech in Computer Science and Engineering
