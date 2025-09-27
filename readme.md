# Sowing Success: How Machine Learning Helps Farmers Select the Best Crops

## Overview
This project applies machine learning to support data-driven crop selection by analyzing key soil metrics. By leveraging a classification approach, the model identifies which soil attributes are most predictive of optimal crop choice, enabling smarter and more efficient agricultural decision-making.

## Dataset
The dataset (`soil_measures.csv`) contains 2,200 records with the following features:
- **N**: Nitrogen content ratio in the soil  
- **P**: Phosphorous content ratio in the soil  
- **K**: Potassium content ratio in the soil  
- **pH**: Acidity/alkalinity level of the soil  
- **crop**: Target variable representing the optimal crop for given soil conditions  

## Methodology
1. Data loading, exploration, and preprocessing  
2. Feature evaluation using multinomial logistic regression  
3. Performance comparison via weighted F1 scores  
4. Identification of the most predictive soil attribute  

## Key Findings
- Potassium (K) demonstrated the strongest individual predictive power, achieving the highest weighted F1 score.  
- No single feature is sufficient for accurate classification, underscoring the importance of multivariate modeling.  
- Combining soil features provides a more reliable basis for crop prediction and agricultural decision-making.  

## Deliverables
- **notebook.ipynb**: Interactive Jupyter Notebook with code and analysis  
- **notebook.pdf**: Exported version of the notebook for quick reference  
- **soil_measures.csv**: Dataset used in the project  

## Applications
- Assisting farmers in making informed crop selection decisions  
- Optimizing soil testing priorities under budget constraints  
- Laying the foundation for scalable agricultural decision-support systems  
