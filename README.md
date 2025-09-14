# Machine Learning - Gradient Boosting Trees
This project was developed for the Machine Learning I course (BSc in Artificial Intelligence and Data Science, University of Porto, 2024/2025).

# Authors
* Carolina Proença
* Eduarda Neves
* Maria Morais

# Goals  
- Gain a theoretical and empirical understanding of the Gradient Boosting Trees algorithm (inspired by XGBoost). 
- Explore how class imbalance affects model performance.  
- Propose, implement, and evaluate modifications (class weighting and hellinger distance gain) to improve the algorithm’s ability to predict the minority class.  

# Project Overview  
Standard supervised machine learning algorithms aim to approximate a function mapping predictors to a target variable.  
However, in real-world scenarios, data challenges like noise, outliers, and class imbalance degrade performance.  

This project focuses on class imbalance, where the minority class represents less than 20% of the samples.  
Our goal was to make Gradient Boosting Trees more robust to this issue while preserving overall model quality.

# Key Results  
- **Baseline model:** Mostly predicted the majority class (minority class F1 ≈ 0 in several datasets).  
- **Class Weights:** Significantly improved minority class F1 score, with no negative impact on other metrics.  
- **Hellinger Gain:** Alone, had little effect; combined with class weights, results were similar to class weights only. 

# Project Structure
- class_imbalance/ and cleaned_datasets/ - datasets used 
- interpretation_of_results.pdf - detailed analysis of the results
- notebook.ipynb - jupyter notebook for the submission with all the code
- PracticalAssignment_ML1.pdf - assignment
- presentation_slides.pdf - presentation slides focusing on the main issues 
- resultados_gbm_antes.csv - results of the unmodified algorithm
- resultados_gbm_weights.csv - results using class weights
- resultados_gbm_splits.csv - results using hellinger gain
- resultados_gbm_weights_splits.csv - results using both methods
- sklearn_comparison_results.csv - results of the scikit-learn’s algorithm