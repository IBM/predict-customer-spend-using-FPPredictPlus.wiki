# Short title

Predict customer spend using FP Predict Plus

# Long title

How to use FP Predict Plus operator from Red Hat Market for predicting customer spend

# Author

* Sharath Kumar R K  <sharrkum@in.ibm.com>
* Manjula G Hosurmath  <mhosurma@in.ibm.com>

# URLs

### Github repo

* [Predict customer spend using FP Predict Plus](https://github.com/IBM/predict-customer-spend-using-FPPredictPlus)

### Other URLs

* NA

# Summary

In this code pattern, we will focus on predicting customer spend using historical data and demonstrate the automated process of building models using `FP Predict plus operator` from Red Hat Marketplace.

# Technologies

* [Artificial Intelligence](https://developer.ibm.com/technologies/artificial-intelligence/): Any system which can mimic cognitive functions that humans associate with the human mind, such as learning and problem solving.

* [Data Science](https://developer.ibm.com/code/technologies/data-science/): Systems and scientific methods to analyze structured and unstructured data in order to extract knowledge and insights.

* [Analytics](https://developer.ibm.com/code/technologies/analytics/): Analytics delivers the value of data for the enterprise.

# Description

**`Machine learning`** is a large field of study that overlaps with and inherits ideas from many related fields such as artificial intelligence. The focus of the field is learning, that is, acquiring skills or knowledge from experience. Most commonly, this means synthesizing useful concepts from historical data. As such, there are many different types of learning that you may encounter as a practitioner in the field of machine learning from whole fields of study to specific techniques.

**`Regression`** in machine learning and statistics is a supervised learning approach in which the computer program learns from the data given to it and make new observations or predictions. In this technique, the target variable has continuous values ranging from zero to infinity. 

Examples of regression problems include:

* Given historical data, predict the temperature
* Given historical data, predict the sales
* Given historical data, predict the house price
* Given historical data, predict customer spend (`this code pattern`)

# Flow

![](https://github.com/IBM/predict-customer-spend-using-FPPredictPlus/blob/master/images/architecture.png)

1. User logs into FP Predict Plus platform using an instance of FP Predict plus operator.
2. User uploads the data file in the CSV format to the Kubernetes storage on the platform.
3. User initiates the model building process using FP Predict Plus operator on OpenShift cluster and create pipelines.
4. User evaluates different pipelines from FP Predict Plus and selects the best model for deployment.
5. User generates accurate predictions by using the deployed model.

# Instructions

Find the detailed steps for this pattern in the [readme file](https://github.com/IBM/predict-customer-spend-using-FPPredictPlus/blob/master/README.md). The steps will show you how to:

1.  Add the data
2.  Create a job
3.  Review the job details
4.  Analyze results
5.  Download the results & model file
6.  Prediction using new data
7.  Create predict job
8.  Check job summary
9.  Analyze results of predict job
10. Download predicted results

# Components and services

* [Red Hat Marketplace](https://marketplace.redhat.com/en-us): A simpler way to buy and manage enterprise software, with automated deployment to any cloud.

* [FP Predict Plus](https://marketplace.redhat.com/en-us/products/fp-predict): An Automated, self learning, and Multi Modeling AI that handles Discrete Target variable, Continuous Target variable and Time series data with no need for coding.

* [Red Hat OpenShift Container Platform](https://www.openshift.com/): Empower developers to innovate and ship faster with the leading hybrid cloud, enterprise container platform.

# Runtimes

* NA

# Related IBM Developer content

* [Install and setup FP predict Plus operator on OpenShift cluster](https://github.com/IBM/getting-started-with-fppredictplus)
* [Fraud prediction using FP Predict Plus](https://github.com/IBM/fraud-prediction-using-FPPredictPlus)
