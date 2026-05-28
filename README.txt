README – Neural Computing Individual Coursework
--------------------------------------------------

Student: Lina Bouziani (240058385)  
Module: INM427 Neural Computing  
Project Title: Stellar Classification using Enhanced MLP and SVM  

Setup Instructions:
---------------------
This project uses Google Colab and Python. To run locally or in Colab, ensure the following Python packages are installed:

pip install numpy pandas matplotlib seaborn torch scikit-learn skorch joblib tqdm

Folder Structure:
--------------------
NECO_Coursework_Submission/
│
├── code.ipynb                # Main Python code (in Colab format)
├── mlp_model.pth             # Trained MLP model weights
├── svm_model.pkl             # Trained SVM model using joblib
├── X_test.csv                # Held-out test features
├── y_test.csv                # Held-out test labels
├── bar_comparison_mlp_vs_svm1.png    # Evaluation bar chart
├── roc_curve_comparison1.png         # ROC Curve plot
├── confusion_mlp.png         # MLP confusion matrix
├── confusion_svm.png         # SVM confusion matrix
├── mlp_accuracy_curve.png    # MLP training curve
├── video.mp4                 # Video presentation (5–10 minutes)
├── code.pdf         # PDF printout of the code
├── supplementary.pdf         # Glossary and supplementary material
└── README.txt                # This file

Requirements:
---------------------
NumPy== 2.0.2
Pandas== 2.2.2
Matplotlib== 3.10.0
Seaborn== 0.13.2
PyTorch== 2.6.0+cu124
Scikit-learn== 1.6.1
Skorch== 1.1.0 (may have to re-install as I had to / run 1st code block)
---------------         %pip install skorch joblib tqdm --quiet

Loading Saved Models Without Retraining:
---------------------------------------------------
You can evaluate the saved models directly on the test set using the "3. Loading Test Set For Reusability" section of `code.ipynb`. The models (`mlp_model.pth` and `svm_model.pkl`) and test data (`X_test.csv`, `y_test.csv`) are all pre-saved.

Steps to follow in Colab or locally:
1. Extract all the files from the zip file
2. Ensure all files are in the same directory and folder / Change directory (cd) to the extracted folder
3. Mount Google Drive (if applicable)
4. Print to list all correct files in folder - print(os.listdir(GOOGLE_DRIVE_PATH))
5. Run the section under:
   "3. Loading Test Set For Reusability"
   "Loading and Evaluating: MLP"
   "Loading and Evaluating: SVM"
6. To run figures generated based on best trained models run section:
   "4. Figures"
   "Bar Chart Comparing MLP vs SVM Metrics"
   "ROC - MLP vs. SVM"
   "Confusion Matrices - MLP vs. SVM"

   "Training Loss and Accuracy Curve (MLP)"--This cannot be recovered from the saved model weights directly, as it requires runtime training data available only in the training phase.
	

This will:
- Load test set
- Load saved models
- Output classification reports and evaluation metrics
- Generate plots again if needed

Reproducibility
-------------------
All preprocessing steps (scaling, train-test split) and hyperparameters are fixed using `random_state=42` for consistent results. The models were manually tuned, and best configurations selected for comparison.

Results Summary
-------------------
- Best MLP: Accuracy = 87%, F1 = 0.8778, ROC-AUC = 0.9198
- Best SVM: Accuracy = 88%, F1 = 0.8815, ROC-AUC = 0.9282

The SVM marginally outperforms MLP across multiple evaluation metrics.
 
References
--------------
Please refer to the main report and supplementary PDF for all academic citations and references used