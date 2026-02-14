Naive Bayes Customer Classifier (Flask)

Overview
--------
This repository contains a small Flask web application that loads a trained Gaussian Naive Bayes model and predicts customer type (HORECA vs Retail) based on purchase categories. The web UI is served from `templates/index.html` and the model is loaded from `gnb.pkl`.

Repository layout
-----------------
- `app.py` - Flask application and prediction logic.
- `requirement.txt` - Python dependencies (use with pip).
- `Wholesale customers data.csv` - dataset used for analysis/training.
- `Wholesale_customers.ipynb` - Jupyter notebook with training/EDA.
- `gnb.pkl` - (not included) trained Gaussian Naive Bayes model (pickle file).
- `templates/index.html` - HTML template for the web form.

Prerequisites
-------------
- Python 3.8+ (tested on 3.8/3.9/3.10)
- pip

Install dependencies
--------------------
Open PowerShell in the project directory and run:

    pip install -r requirement.txt

If you have a virtual environment, activate it first.

Run the app
-----------
Option A (recommended / simple):

    python app.py

This will start Flask using the built-in server on http://127.0.0.1:5000 by default.

Option B (Flask CLI):

    $env:FLASK_APP = 'app.py'; $env:FLASK_ENV = 'development'; flask run

(Use PowerShell syntax for setting environment variables.)

Model file
----------
The app expects a pickle file named `gnb.pkl` in the project root. This file must contain a trained sklearn GaussianNB model saved with `pickle.dump(model, f)`.
If `gnb.pkl` is missing, the app will fail to start. If you need to re-train the model, see `Wholesale_customers.ipynb`.

Using the web UI
----------------
Open http://127.0.0.1:5000 in your browser. The form expects the following fields (names used by `app.py`):
- `Fresh`
- `Milk`
- `Grocery`
- `Frozen`
- `Detergents_Paper`
- `Delicassen`

Enter numeric purchase amounts and submit. The app applies a log1p transform to inputs and uses the model to predict the customer type and show a confidence score.

Troubleshooting
---------------
- "ModuleNotFoundError" or missing dependency: run `pip install -r requirement.txt`.
- "FileNotFoundError: gnb.pkl": ensure `gnb.pkl` is in the project root.
- Pickle/version mismatch errors: re-train and re-pickle the model using the notebook or re-create the model in a matching sklearn version.

Notes and next steps
--------------------
- Consider adding `gnb.pkl` (if permissible) or a script to re-train and export the model.
- Add basic unit tests for the prediction function.
- Add a `requirements.txt` (plural) or pin versions inside `requirement.txt` for reproducible installs.

License
-------
Include a license if you plan to distribute this. Currently none is specified.

Contact
-------
For questions or improvements, update the repository or open an issue.