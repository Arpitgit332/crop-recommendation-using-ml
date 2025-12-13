# 🌱 Smart Crop Recommendation System

A Machine Learning-powered web application that helps farmers and agriculturalists recommend the best crop to grow based on specific soil and environmental parameters.

## 📝 Project Overview
Agriculture is the backbone of the economy, but choosing the right crop is often difficult due to varying soil and climate conditions. This project solves that problem by using historical data and machine learning to predict the optimal crop for a specific set of conditions, maximizing yield and profitability.

## 🛠️ Technologies Used
* **Python**: Core programming language.
* **Flask**: Web framework for creating the user interface.
* **Scikit-Learn**: For the Random Forest Classifier model and data preprocessing.
* **Pandas & NumPy**: For data manipulation and numerical calculations.
* **HTML/CSS**: For the frontend web form.

## 🔍 How It Works
The system uses a pre-trained **Random Forest Classifier** model. It takes 7 key input parameters from the user, processes them using MinMax and Standard scalers to match the training data format, and predicts one of 22 possible crops.

### Input Parameters
The user enters the following data points:
1.  **Nitrogen (N)**: Ratio of Nitrogen content in soil.
2.  **Phosphorus (P)**: Ratio of Phosphorus content in soil.
3.  **Potassium (K)**: Ratio of Potassium content in soil.
4.  **Temperature**: Average temperature in °C.
5.  **Humidity**: Relative humidity in %.
6.  **pH**: pH value of the soil.
7.  **Rainfall**: Rainfall in mm.

### Supported Crops
The model can recommend the following crops:
Rice, Maize, Jute, Cotton, Coconut, Papaya, Orange, Apple, Muskmelon, Watermelon, Grapes, Mango, Banana, Pomegranate, Lentil, Blackgram, Mungbean, Mothbeans, Pigeonpeas, Kidneybeans, Chickpea, Coffee.

## 🚀 How to Run Locally

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git](https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git)
    ```
2.  **Navigate to the project directory:**
    ```bash
    cd YOUR_REPO_NAME
    ```
3.  **Create a virtual environment:**
    ```bash
    python -m venv venv
    ```
4.  **Activate the virtual environment:**
    * Windows: `.\venv\Scripts\activate`
    * Mac/Linux: `source venv/bin/activate`
5.  **Install dependencies:**
    ```bash
    pip install flask numpy pandas scikit-learn==1.3.2
    ```
6.  **Run the application:**
    ```bash
    python app.py
    ```
7.  Open your browser and go to: `http://127.0.0.1:5000`

## 📂 Project Structure
* `app.py`: The main Flask application file.
* `model.pkl`: The trained Random Forest model.
* `standscaler.pkl` & `minmaxscaler.pkl`: Scalers used for data preprocessing.
* `templates/`: Contains the HTML files for the web interface.
* `Crop_recommendation.csv`: The dataset used for training.

## 📊 Dataset
The dataset used for training includes parameters like Nitrogen, Phosphorus, Potassium, Temperature, Humidity, pH, and Rainfall. It allows the model to learn the specific requirements for various crops.