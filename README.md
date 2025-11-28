# Perceptron From Scratch (PyTorch)

This project implements a simple **Perceptron** from scratch using **PyTorch**, along with
visualizations showing weight updates and loss history across training epochs.

The notebook demonstrates:
- Forward pass
- Sigmoid activation
- Manual weight updates
- Loss computation
- Visualizing training progress with Matplotlib

---

## 📌 Features

- Custom Perceptron class (PyTorch tensors only)
- Gradient-free learning using manual updates
- Weight history tracking for plotting
- Loss history visualization
- Synthetic 2D dataset for binary classification

---

## 📂 Project Structure

project/
│
├── perceptron.ipynb # Main notebook
├── requirements.txt
├── .gitignore
└── README.md

yaml
Copy code

---

## 🔧 Installation

Create and activate a virtual environment (recommended):

```bash
python -m venv venv
source venv/bin/activate   # macOS/Linux
venv\Scripts\activate      # Windows
Install dependencies:

bash
Copy code
pip install -r requirements.txt
🚀 Usage
Launch Jupyter Notebook:

bash
Copy code
jupyter notebook
Open perceptron.ipynb and run all cells.

📊 Visualizations
The notebook generates:

✔ Weight Adjustments Over Time
Plots how each weight changes every epoch.

✔ Average Sample Loss Over Time
Shows whether the perceptron is learning effectively.

🧠 Requirements
Python 3.8+

PyTorch

NumPy

Matplotlib

Jupyter (optional)

📝 License
This project is open-source and available under the MIT License.