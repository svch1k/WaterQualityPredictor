# WaterQualityPredictor
Authors: Savva Novikov, Mikel Carrasco Tajo, Matis Tõnisson <br></br> The motivation for this project was to apply the data science methods learned in this course to a real-world problem that specialists work with daily. The project aims to predict nitrogen levels in Estonian rivers using aggregated data collected from 1991 to 2014.

The goals of this project are: <br></br>
Goal 1: Clean and explore the annual river water quality data for Estonia, handle missing values, and build a modelling dataset for total nitrogen.<br> </br> 
Goal 2: Compare Linear Regression and Random Forest for predicting total nitrogen, using a time-based split (train on earlier years, test on later years) and MAE, RMSE and R². <br></br> 
Goal 3: Assess how well the models predict total nitrogen on later years and whether their performance is better than a simple mean-based baseline. <br></br>

How to repeat our analysis:
<ul>
  <li>Load the Waterbase ICM data.</li>
  <li>Filter to river records and the selected substances; remove summer-only measurements.</li>
  <li>Pivot the data so each row represents one site and year, then apply the documented cleaning rules.</li>
  <li>Split the data by year into fit, validation, and test periods.</li>
  <li>Fit the baseline and regression models, handling missing predictors using medians calculated from the fit data.</li>
  <li>Select the model using validation MAE, then evaluate it once on the held-out test years.</li>
</ul>
