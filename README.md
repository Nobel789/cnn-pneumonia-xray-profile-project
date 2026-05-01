# CNN Pneumonia Detection from Chest X-Ray Images

This repository contains a portfolio machine learning project that uses a **Convolutional Neural Network (CNN)** to classify chest X-ray images as either **Normal** or **Pneumonia**.

The project is written as a Jupyter Notebook and uses **PyTorch** for deep learning.

## Project Goal

The goal of this project is to demonstrate how CNNs can be used for medical image classification.

The model learns visual patterns from chest X-ray images and predicts whether an image belongs to one of two classes:

- Normal
- Pneumonia

## Repository Files

```text
cnn-pneumonia-xray-profile-project/
├── README.md
├── .gitignore
├── requirements.txt
├── LICENSE
├── Data_README.md
└── cnn_pneumonia_xray_prediction.ipynb
```

## Main Notebook

### `cnn_pneumonia_xray_prediction.ipynb`

The notebook includes:

- Importing required Python libraries
- Setting random seeds for reproducibility
- Loading chest X-ray image data
- Counting Normal and Pneumonia images
- Applying image transformations
- Creating PyTorch DataLoaders
- Visualizing sample X-ray images
- Understanding CNN output size
- Building a simple CNN model
- Using ResNet18 for transfer learning
- Defining loss function and optimizer
- Training the model
- Evaluating model performance

## Tools and Libraries

This project uses:

- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- scikit-learn
- Jupyter Notebook

## Dataset Structure

The notebook expects the image dataset to be organized like this:

```text
data/
└── chest_xray/
    ├── train/
    │   ├── normal/
    │   └── pneumonia/
    ├── val/
    │   ├── normal/
    │   └── pneumonia/
    └── test/
        ├── normal/
        └── pneumonia/
```

The dataset is **not included** in this repository.

Do not upload private medical data or restricted course data to GitHub. Only use public datasets or datasets that you have permission to share.

See `Data_README.md` for more information.

## How to Run This Project

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/cnn-pneumonia-xray-profile-project.git
cd cnn-pneumonia-xray-profile-project
```

Replace `YOUR-USERNAME` with your GitHub username.

### 2. Create a Virtual Environment

For Windows:

```bash
python -m venv venv
venv\Scripts\activate
```

For macOS or Linux:

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install the Required Libraries

```bash
pip install -r requirements.txt
```

### 4. Add the Dataset

Create this folder structure inside the project:

```text
data/chest_xray/
```

Then place your image folders inside it:

```text
train/
val/
test/
```

Each split should contain:

```text
normal/
pneumonia/
```

### 5. Open the Notebook

```bash
jupyter notebook
```

Then open:

```text
cnn_pneumonia_xray_prediction.ipynb
```

Run the notebook cells from top to bottom.

## Important Notes

This project is for learning and portfolio demonstration only.

It is **not** a medical diagnostic tool. A trained CNN model should not be used for real clinical decisions without professional validation, regulatory review, and expert medical oversight.

## Skills Demonstrated

This project demonstrates:

- Deep learning with PyTorch
- CNN model building
- Transfer learning with ResNet18
- Medical image classification workflow
- Image preprocessing with Torchvision
- DataLoader creation
- Model training and evaluation
- GitHub portfolio project organization

## Future Improvements

Possible improvements include:

- Add accuracy and loss plots
- Add confusion matrix
- Add classification report
- Compare simple CNN vs ResNet18
- Add Grad-CAM visualization for model explainability
- Add a Streamlit demo app
- Save trained model weights
- Improve README with final results after training

## Author

Created by **Nobel789** as a healthcare AI and deep learning portfolio project.

## License

This project is licensed under the MIT License.
