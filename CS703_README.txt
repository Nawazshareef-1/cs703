CS 703 FINAL SUBMISSION - RUN INSTRUCTIONS
================================================

PROJECT
Sentiment Analysis of Amazon Product Reviews Using NLP
Student: Nawaz Shareef Mohammed

REQUIRED DIRECTORY
1. On a Windows computer, create exactly:
   C:\CS703\

2. Put these files directly in C:\CS703\:
   - CS703_Final_Combined_Project_Revised.ipynb
   - Reviews.csv
   - README.txt
   - requirements.txt

3. Do not rename Reviews.csv. The notebook expects:
   C:\CS703\Reviews.csv

INSTALLATION
Open Command Prompt and run:
   py -m pip install -r C:\CS703\requirements.txt

Optional spaCy language model:
   py -m spacy download en_core_web_sm

The language model is optional. If it is unavailable, the notebook uses a deterministic
fallback and continues without downloading anything.

HOW TO RUN
1. Start Jupyter Notebook or JupyterLab.
2. Open C:\CS703\CS703_Final_Combined_Project_Revised.ipynb.
3. Choose Kernel > Restart Kernel and Run All Cells.
4. Allow the 50,000-review normalization and model training cells to finish.
5. Confirm that no red traceback appears.

GENERATED FILES
The notebook creates:
   C:\CS703\phase3_final_dataset.csv
   C:\CS703\outputs\
   C:\CS703\model_artifacts\

DATASET ACCESS
Submit Reviews.csv directly with the notebook so the assessor needs no account, special ID,
or password. For provenance, the public Stanford SNAP project page is:
https://snap.stanford.edu/data/web-FineFoods.html

IMPORTANT
- The Stanford page supplies raw text in a different format. The notebook expects the exact
  Reviews.csv used in the project.
- All code paths are based on C:\CS703\. Do not move the dataset into a separate Downloads,
  Desktop, Colab, Kaggle, or data folder.
- Each major chart is followed by an explanation of what its findings mean for the business
  problem, model choice, deployment risk, or monitoring plan.
