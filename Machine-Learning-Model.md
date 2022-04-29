# Machine Learning Model
Our machine learning model utilizes data clustering and implements a K Neighbors Regressor model with multiple inputs and outputs.

The source code for this model can be found in Linear_Reg.py, which would create the pickle object for the model and output in terminal/

## 1. Data Clustering
As pictured below, our model will first cluster, or group, data points by altitude.
### Pre-clustered Data 
![1](https://user-images.githubusercontent.com/60190424/165848978-860167fc-67c1-45ff-bd38-24f603f8e09e.PNG)

### Clustered Data 
![2](https://user-images.githubusercontent.com/60190424/165849086-109d875b-8e4b-4a2b-b696-1221558944c7.PNG)

## 2. K Neighbors Regressor
The regressor model predicts network speeds with multiple parameters/outputs and evaluates it.

### Parameters
Altitude, Latitude, Longitude
### Produced Output
Download speed, Upload speed
### Evaluation of Model
Mean Absolute Error, Mean Square Error, Root Mean Square Error, R-squared score ("Accuracy")

![3](https://user-images.githubusercontent.com/60190424/165849944-03a0879c-6705-4d79-bf05-14cfae1c5ad2.PNG)

## 3. Installation
1. Retrieve Data from the Google Firebase Realtime Database.
2. Convert the JSON file retrieved by executing the JSON_to_CSV.py file
3. Running the Linear_Reg.py will show predicted network speed, error rates, and accuracy.





