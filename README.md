# loan_approval_prediction_project
A loan approval prediction project exploring data cleaning, model training, overfitting, and class imbalance handling with SMOTE.
 
##  Overview  
Built and evaluated classification models on loan applicant data. The project focused on handling imbalanced data and testing different models for fairness and accuracy.  

## Steps  
- Cleaned data (removed unnecessary columns, checked for duplicates).  
- Encoded categorical features into numerical values.  
- Trained Logistic Regression and Decision Tree models.  
- Applied SMOTE (Synthetic Minority Oversampling Technique) to handle class imbalance.  
- Evaluated models with accuracy, precision, recall, F1-score, and confusion matrix.  

## Results  
- Logistic Regression: good baseline but weaker on rejected loans.  
- Decision Tree: ~98% accuracy, but showed overfitting.  
- Balancing with SMOTE made predictions fairer across both classes.  

## Key Learnings  
- Balancing datasets is crucial.  
- Accuracy alone can be misleading on imbalanced data.  
- Overfitting needs to be watched for in powerful models like Decision Trees.  




