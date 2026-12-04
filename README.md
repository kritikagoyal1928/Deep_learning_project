# Power Plant Energy Prediction Using Deep Learning (PyTorch)

📌 **Project Overview**

This project focuses on predicting electrical power output (PE) from a Combined Cycle Power Plant using Artificial Neural Networks (ANN) implemented with PyTorch.

The model uses environmental and operational variables, including ambient temperature, exhaust vacuum, ambient pressure, and relative humidity, to predict the plant’s electrical energy output.

The objective is to build, train, and evaluate a deep learning regression model that accurately estimates power generation based on changing environmental conditions.

🎯 **Problem Statement**

Electrical power generation in combined cycle power plants is influenced by several environmental factors. Accurately predicting power output can help improve operational planning, performance monitoring, and energy management.

This project uses supervised learning to understand the relationship between four input variables and electrical power output.

📊 **Dataset Description**

The dataset contains 9,568 observations and 5 columns.

Feature	Description	Role
AT	Ambient Temperature	Input
V	Exhaust Vacuum	Input
AP	Ambient Pressure	Input
RH	Relative Humidity	Input
PE	Electrical Power Output	Target

* Total observations: 9,568
* Input features: 4
* Target variable: 1
* Missing values: None

🛠️ **Technologies & Libraries**

* Python
* Pandas – Data manipulation
* NumPy – Numerical computations
* Matplotlib – Data visualization
* Scikit-learn – Data preprocessing, train-test split, and evaluation
* PyTorch – Artificial Neural Network development

⚙️ **Project Workflow**

1. Data Loading and Exploration

* Loaded the dataset using Pandas.
* Examined dataset dimensions and data types.
* Checked for missing values.
* Identified independent and dependent variables.

2. Data Preprocessing

* Separated input features (AT, V, AP, RH) and target variable (PE).
* Split the dataset into training and testing sets.
* Used an 80:20 train-test split.
* Applied StandardScaler to normalize input features.

3. Tensor Conversion

Converted the scaled NumPy arrays into PyTorch tensors using torch.float32.

Created training and testing datasets using TensorDataset and DataLoader.

* Batch size: 32
* Training data shuffled during training.

4. Model Architecture

Developed a feedforward Artificial Neural Network using PyTorch.

Architecture:

Layer	Configuration
Input Layer	4 neurons
Hidden Layer 1	6 neurons + ReLU
Hidden Layer 2	6 neurons + ReLU
Output Layer	1 neuron

The network uses ReLU activation functions in the hidden layers and produces a continuous numerical output for regression.

5. Model Training

Parameter	Value
Model	Artificial Neural Network
Framework	PyTorch
Loss Function	Mean Squared Error (MSE)
Optimizer	Adam
Epochs	100
Batch Size	32
Learning Rate	PyTorch Adam default

The model was trained using forward propagation, loss calculation, backpropagation, and optimizer updates.

Validation loss was monitored after each epoch, and the best-performing model checkpoint was saved as best_model.pt.

6. Model Evaluation

Evaluated the trained model using:

* Mean Squared Error (MSE)
* R² Score

📈 **Model Performance**

The model achieved the following results:

Evaluation Metric	Result
Training MSE	19.51
Testing MSE	17.82
R² Score	0.938

Interpretation:

* The testing MSE of approximately 17.82 indicates relatively low prediction error.
* The R² score of 0.938 indicates that the model explains approximately 93.77% of the variance in electrical power output on the test dataset.
* The similar training and testing performance suggests good generalization.

📉 **Training and Validation Loss**

The training and validation losses were monitored across 100 epochs.

The model showed substantial loss reduction during the initial training epochs, followed by convergence toward a relatively stable loss.

The best model checkpoint was retained based on validation loss.

🔍 **Actual vs. Predicted Values**

The model generated predictions on the test dataset and compared them against actual electrical power output values.

This comparison helped assess how closely the ANN predictions matched real observations.

📁 **Project Structure**

```text
Power-Plant-Energy-Prediction/
│
├── powerplant_data.csv
├── power_plant_prediction.ipynb
├── best_model.pt
└── README.md
``` 
🚀 **How to Run the Project**

1. Clone the repository

git clone YOUR_GITHUB_REPOSITORY_URL

2. Navigate to the project directory

cd Power-Plant-Energy-Prediction

3. Install dependencies

pip install pandas numpy matplotlib scikit-learn torch

4. Open the Jupyter Notebook

jupyter notebook

5. Run the notebook

Open power_plant_prediction.ipynb and execute the cells sequentially.

💡 **Key Learnings**

* Implemented an end-to-end deep learning regression workflow.
* Worked with PyTorch tensors, TensorDataset, and DataLoader.
* Built a custom Artificial Neural Network using nn.Module.
* Implemented forward propagation and backpropagation.
* Applied Adam optimization and MSE loss.
* Implemented model checkpointing based on validation loss.
* Evaluated regression performance using MSE and R².

🔮 **Future Improvements**

* Experiment with different ANN architectures and hidden layer sizes.
* Perform hyperparameter tuning.
* Compare ANN performance against Linear Regression and Random Forest.
* Implement early stopping to prevent unnecessary training.
* Experiment with learning rate scheduling.
* Deploy the trained model through a REST API for real-time predictions.


Project Category: Deep Learning | Artificial Neural Networks | Regression | Predictive Modeling

Framework: PyTorch
