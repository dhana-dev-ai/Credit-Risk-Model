# Credit Risk Model

This project is a Streamlit web application for predicting the credit risk of a loan applicant based on their financial and personal information.

## Features
- User-friendly web interface built with Streamlit
- Predicts credit risk, credit score, and rating
- Uses a pre-trained machine learning model

## Project Structure
- `main.py`: Streamlit app entry point
- `prediction_helper.py`: Helper functions for data preparation and prediction
- `artifacts/model_data.joblib`: Trained model and scaler
- `requirements.txt`: Python dependencies

## Setup Instructions
1. **Clone the repository and navigate to the project folder:**
	```
	git clone <repo-url>
	cd "Credit Risk Model/Credit-Risk-Model"
	```
2. **Create and activate a virtual environment (optional but recommended):**
	```
	python -m venv ml_env
	.\ml_env\Scripts\activate
	```
3. **Install dependencies:**
	```
	pip install -r requirements.txt
	```

## Running the App
1. Make sure the virtual environment is activated.
2. Run the Streamlit app:
	```
	streamlit run main.py
	```
3. The app will open in your browser. Enter applicant details to get a credit risk prediction.

## Notes
- The model file (`artifacts/model_data.joblib`) must be present for predictions to work.
- All required Python packages are listed in `requirements.txt`.

## License
See the LICENSE file for details.
