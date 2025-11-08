 AI-Based Energy Theft Detection in Smart Grids  
### Week 2 – Model Selection and Building  
**Internship:** Shell | Edunet Foundation Virtual Internship (AI – Energy Domain)  
**Intern:** N. Dravinesh  

Objective
The main objective of Week 2 is to build and train an AI model capable of detecting abnormal electricity consumption patterns that may indicate energy theft.  
Using the preprocessed smart meter data from Week 1, various features were extracted and used to train a classification model to differentiate between *normal* and *theft-suspected* energy usage.

Work Done in Week 2
- Loaded the cleaned dataset prepared during Week 1.  
- Performed **feature engineering** to extract meaningful attributes such as average, maximum, minimum, and standard deviation of energy usage per household.  
- Created a **synthetic labeling mechanism** based on statistical thresholds to identify theft-suspected cases.  
- Trained a **Random Forest Classifier** model to classify data points as *normal* or *theft-suspected*.  
- Evaluated the model using metrics such as Accuracy, Precision, Recall, and F1-Score.  
- Visualized the confusion matrix to better understand the model’s prediction quality.  

Key Learnings
- Understood how to transform raw data into features suitable for model training.  
- Learned to apply supervised classification techniques using Random Forest.  
- Gained insights into how energy consumption patterns can be analyzed using AI.  
- Improved understanding of evaluation metrics for classification models.

Model Performance
| Metric | Result |
|--------|---------|
| Accuracy | ~90% (approximate) |
| Precision | High for normal usage detection |
| Recall | Moderate, due to synthetic labeling |
| F1 Score | Balanced performance across classes |

*Note: Metrics may vary depending on random splits and parameter tuning.*

Tools and Libraries Used
- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Matplotlib  
- Seaborn  
- Google Colab  



Week2/
┣ 📄 Week2_Model.ipynb → Model training & evaluation code
┣ 📄 energy_theft_rf_model.pkl → Saved Random Forest model
┗ 📄 README.md → Project documentation



Results Summary
The trained model successfully differentiates between regular and suspicious electricity usage based on consumption behavior.  
Although the dataset used for Week 2 contains simulated theft labels, the model demonstrates the potential of AI to detect energy theft in smart grid systems.

 Next Steps (Week 3 Preview)
- Perform model optimization using GridSearchCV.  
- Fine-tune hyperparameters to improve accuracy and stability.  
- Prepare the project presentation (PPT) highlighting model workflow, visuals, and results.

