# Chance of Admission Prediction

This is a simple machine learning project I put together to predict the probability of someone getting into a graduate program based on their academic profile.

### What’s in here?
The main part of the project is the Jupyter notebook (`Chabce_of_Admission.ipynb`) which contains all the data cleaning, feature scaling, and model training.

### How it works
The model takes several factors into account:
- **Test Scores**: GRE and TOEFL.
- **Academics**: CGPA and the rating of your previous university.
- **Profile**: Statement of Purpose (SOP), Letters of Recommendation (LOR), and Research experience.

I used a **Linear Regression** model because it's straightforward and provides a clear probability of admission.

### Dataset
The data is fetched directly from the YBI Foundation's dataset repository.

### How to use it
You can open the `.ipynb` file in Google Colab or any local Jupyter environment. Make sure you have `pandas`, `numpy`, and `scikit-learn` installed to run the code.
