# Auditing Fairness in Criminal Risk Scores (COMPAS)

Working with the ProPublica **COMPAS** recidivism dataset to ask what "fair" means for a risk-prediction model.

1. [Exploration and baseline classifier](01_exploration.ipynb): EDA by race, age, and priors, plus a logistic-regression risk model
2. [Fairness definitions](02_fairness_definitions.ipynb): measuring the model with **group fairness** (equal outcomes across groups) and **calibration** (equal meaning of a score across groups), and seeing that they disagree
3. [Building a fairer model](03_building_a_fairer_model.ipynb): removing protected attributes, then designing and defending a model against the chosen fairness criterion

<sub>Completed from a public AI-ethics notebook series by Trenton Chang and Lindsay Sanneman; data from ProPublica's [compas-analysis](https://github.com/propublica/compas-analysis).</sub>
