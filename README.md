# Loan-Prediction
Predicting Loan State with SVM method, preprocessing and feature selction

## Tech :hammer_and_wrench: Languages and Tools :

<div>
  <img src="https://github.com/devicons/devicon/blob/master/icons/python/python-original.svg" title="Python" alt="Python" width="40" height="40"/>&nbsp;
  <img src="https://github.com/devicons/devicon/blob/master/icons/jupyter/jupyter-original.svg" title="Jupyter Notebook" alt="Jupyter Notebook" width="40" height="40"/>&nbsp;
  <img src="https://assets.st-note.com/img/1670632589167-x9aAV8lmnH.png" title="Google Colab" alt="Google Colab" width="40" height="40"/>&nbsp;
  <img src="https://github.com/devicons/devicon/blob/master/icons/numpy/numpy-original.svg" title="Numpy" alt="Numpy" width="40" height="40"/>&nbsp;
  <img src="https://github.com/devicons/devicon/blob/master/icons/pandas/pandas-original.svg"  title="Pandas" alt="Pandas" width="40" height="40"/>&nbsp;
  <img src="https://github.com/devicons/devicon/blob/master/icons/matplotlib/matplotlib-original.svg"  title="MatPlotLib" alt="MatPlotLib" width="40" height="40"/>&nbsp;
  <img src="https://cdn.worldvectorlogo.com/logos/seaborn-1.svg"  title="seaborn" alt="seaborn" width="40" height="40"/>&nbsp;
  <img src="https://github.com/devicons/devicon/blob/master/icons/scikitlearn/scikitlearn-original.svg"  title="Sci-kit Learn" alt="Sci-kit Learn" width="40" height="40"/>&nbsp;
</div>

## Algorithms used

- Pearson Correlation : for features selection
- SVM algorithm : for training model
- Grid Search : for finding best hyper parameters

### Dataset Structure

| Column | Description | Type |
| ----------- | ----------- | ----------- |
| Id | Unique Loan ID | Int |
| Income | The income person have | Int |
| Age | Age of person | Int |
| Experience | No. of years of experience | Int |
| Married/Single | Married/Single state : single/married | String |
| House_Ownership | House ownership : owned/rented/norent_noown | String |
| Car_Ownership | Car ownership : yes/no | String |
| Profession | The profession person have | String |
| CITY | The city person live | String |
| STATE | The state person live | String |
| CURRENT_JOB_YRS | How many years the person have the job | Int |
| CURRENT_HOUSE_YRS | How many years the person have the house | Int |
| Risk_Flag | Loan State: 0/1 | Int |

## Execution time

For running all sell on hosted runtime it costs about 65 minutes **(around 1 hours)** but there is tips to run it **around 15 minutes**.

But you can just using one kernel for the SVM so here are more details:

- Linear Kernel : **2 min**
- Poly Kernel : **2 min**
- RBF Kernel : **3 min**
- Sigmoid Kernel : **2 min**

and for the finding the optimized hyperparameter you need to run again this kernels but you can optimize the hyperparameters **(Step 10)** and **skip** first training model **(Step 9)**.

the kernels are not have different accuracy the best one is rbf model so run that in the** Step 10** (finding hyperparameter) running time in google colab is just **around 15 min**.




Email- [satvik9994@gmail.com]
LinkedIn- https://www.linkedin.com/in/satvik-chaurasia-gla/
Github- https://github.com/satvik9994
Leetcode- https://leetcode.com/u/satvik_kversee/
