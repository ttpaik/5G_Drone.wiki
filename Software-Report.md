# Machine Learning Model

Our machine learning model utilizes data clustering and implements a K Neighbors Regressor model with multiple inputs and outputs.

The source code for this model can be found in Linear_Reg.py, which would create the pickle object for the model and output in terminal/

## 1. Installation
1. Retrieve Data from the Google Firebase Realtime Database.
2. Convert the JSON file retrieved by executing the JSON_to_CSV.py file
3. Running the Linear_Reg.py will show predicted network speed, error rates, and accuracy.

## 2. Data Clustering
As pictured below, our model will first cluster, or group, data points by altitude.
### Pre-clustered Data 
![1](https://user-images.githubusercontent.com/60190424/165848978-860167fc-67c1-45ff-bd38-24f603f8e09e.PNG)

### Clustered Data 
![2](https://user-images.githubusercontent.com/60190424/165849086-109d875b-8e4b-4a2b-b696-1221558944c7.PNG)

## 3. K Neighbors Regressor
The regressor model predicts network speeds with multiple parameters/outputs and evaluates it.

### Parameters
Altitude, Latitude, Longitude
### Produced Output
Download speed, Upload speed
### Evaluation of Model
Mean Absolute Error, Mean Square Error, Root Mean Square Error, R-squared score ("Accuracy")

![3](https://user-images.githubusercontent.com/60190424/165849944-03a0879c-6705-4d79-bf05-14cfae1c5ad2.PNG)

# Mobile Application

Our data collection mobile application is written in Kotlin and uses the Ookla Speedtest SDK to automate the speed testing process for data collection.  There are options to continuously run tests every 10-20 seconds, even when the application is minimized.  This process greatly reduces the time it takes to assemble data and allows for use even when separated from the mobile device, such as when it is being flown by a drone in the air.


## 1. Installation <br />
Get [Google api keys](https://console.cloud.google.com/apis/enableflow?apiid=maps_android_backend&keyType=CLIENT_SIDE_ANDROID&r=09:99:E5:A3:47:98:40:10:17:0B:8F:3C:53:11:58:19:1C:62:AE:CA;com.example.myapplication&project=capable-code-313408&pli=1)<br />
Get Ookla SDK keys and<br />
val testConfigBgSpeed = "..."<br />
val testConfigBgScan =  "..."

## 2. Usage

To run speed tests:

Open application

Activate GPS tracking slider

Select type of test

“Single Test” for one test, “Background Scan” for continuous testing

To end testing, select “Reinitialize SDK” and close application


## 3. Data Management

When a test is run, its results are automatically sent to our Google Firebase database for use in our predictive model and data visualization.  

## 4. Demo Video

[![IMAGE](https://github.com/Charlieletscode/AtntBlueTeamApp/blob/master/Untitled.png)](https://youtu.be/IevLD48jODc)
https://youtu.be/IevLD48jODc
