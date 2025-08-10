# 🏦 Customer Churn
## 🎓 What Is This Project?
Congratulations! You’ve completed the course in the simulator. Now it’s time to test your skills with a new machine learning task. You’ll work on this project independently.

Once you finish, submit it for review. You’ll receive feedback within 24 hours. Then revise your project and resubmit it.

You may receive multiple rounds of feedback — that’s perfectly normal.

The project is complete once all revisions are approved.

## 📌 Project Description
Beta Bank has noticed a steady monthly decline in its customer base. It’s not dramatic, but it’s noticeable. The bank’s marketing team calculated that retaining existing customers is cheaper than acquiring new ones.

Your task is to predict whether a customer will leave the bank in the near future. You’ve been provided with historical data on customer behavior and contract terminations.

Build a model that maximizes the F1 score. To pass the project, your model must achieve an F1 score of at least 0.59 on the test set. You’ll need to evaluate this yourself.

Additionally, measure the AUC-ROC score and compare it to the F1 score.

## 🛠️ Project Instructions
1. Load and prepare the data. Explain the steps you take.

2. Explore class balance. Train a model without addressing class imbalance. Briefly describe your findings.

3. Improve model quality by addressing class imbalance. Train different models and identify the best one. Summarize your conclusions.

4. Perform final testing.

## 📋 Data Description
The dataset is located at /datasets/Churn.csv. ("Churn" refers to customer attrition.)

Features:

- RowNumber — row index

- CustomerId — unique customer ID

- Surname — last name

- CreditScore — credit score

- Geography — country of residence

- Gender — gender

- Age — age

- Tenure — number of years as a bank customer

- Balance — account balance

- NumOfProducts — number of bank products used

- HasCrCard — has a credit card

- IsActiveMember — customer activity status

- EstimatedSalary — estimated salary

Target:

- Exited — whether the customer left the bank

## ✅ How Will My Project Be Evaluated?
Reviewers will assess:

- How you prepare the data for training

- Whether you handle all feature types correctly

- How clearly you explain preprocessing steps

- How you explore class balance

- Whether you train a baseline model without balancing

- What conclusions you draw from your analysis

- Whether you split the data correctly

- How you handle imbalanced classes

- Whether you conduct training, validation, and final testing properly

- The F1 score your model achieves

- Whether you analyze the AUC-ROC score

- Whether your project is well-structured and your code is clean

Everything you need is covered in previous lessons and cheat sheets.

Good luck! 🚀

