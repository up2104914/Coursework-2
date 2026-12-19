# Coursework-2-up2104914

------------------------
Info about the project
------------------------
This repository contains my course work the the ACT module. Notebook one contains a guide on the usage of a random forest for multiclass classification of tabular data. Notebook two contains the same but using a multilayer perceptron neural network instead. Notebook 3 contains both and an investigation to Q5 being How do choices about data, (i) the amount of training data and (ii) class balance in classification, affect performance?

------------------------------------------
Info about the dataset and my motivation
------------------------------------------

The data set is a sample of SDSS17 which contains 18 different features and 100,000 different objects. The aim is to predict what an object is based of purely the colour filters and the calculated indices - if successful and accurate it would allow the prediction of stellar object purely off the magnitude of their colours. I chose this data set as it contains little missing data and is something familiar to me as of course I am on the PAC course and it hold relevance to my masters project which is a study into the age-metallicity degeneracy in the near ir spectrum which may involve machine learning depending on outcomes of early work. 

As for the motivation of research question 5 I chose this because in my masters project i will be exploring datasets that have a huge amount of features but a limited amount of observations. therefore i wish to explore this topic to gain a greater understanding of how the deficiencies in a data set will affect a model.

I obtained the data set from this website: https://www.kaggle.com/datasets/fedesoriano/stellar-classification-dataset-sdss17/data

----------------------------
Structure of the repository
----------------------------

# Structure of the repository

```text
Coursework-2/
|
|-- README.md
|-- dependencies.txt
|
|-- py/
    |
    |-- functions.py
    |
    |-- Q1_folder/
    |   |-- Q1_notebook.ipynb
    |
    |-- Q2_folder/
    |   |-- Q2_notebook.ipynb
    |
    |-- Q3_folder/
        |-- Q3_notebook.ipynb
```
