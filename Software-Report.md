# Software Report

---

# Machine Learning Model

Our machine learning model utilizes data clustering and implements a K Neighbors Regressor model with multiple inputs and outputs.

The source code for this model can be found in Linear_Reg.py, which would create the pickle object for the model and output in the terminal.

## 1. Data Retrieval

1. All the collected network data is saved in **Google Firebase Realtime Database**.
2. The database is structured with following format:
    
    timestamp (ex: 1646458797415)
    
    |_ altitude
    
    |_ downloadspeed
    
    |_ Latitude
    
    |_ Longitude
    
    |_ ipaddress ...
    
3. From the database, dataset can be easily extracted as a JSON file.

## 2. Data Preprocessing

1. Extracted dataset is converted by executing “JSON_to_CSV.py file”
2. JSON_to_CSV.py converts dataset stored in a JSON file to a CSV file, which enables easy parsing.

## 3. Data Clustering

1. After retrieving the network dataset, our ML model first clusters the data points by altitude.
2. Data clustering reduces error rates by minimizing noise level in the dataset. (Jin X., Han J. (2011) K-Means Clustering. In: Sammut C., Webb G.I. (eds) Encyclopedia of Machine Learning. Springer, Boston, MA. [https://doi.org/10.1007/978-0-387-30164-8_425](https://doi.org/10.1007/978-0-387-30164-8_425))
<img width="367" alt="Screen Shot 2022-05-04 at 6 17 45 PM" src="https://user-images.githubusercontent.com/74872384/166834637-3a5a2b0d-37f5-4ae5-b2d7-1b6df06636bd.png">

1. Network data is collected from numerous altitude values. Our clustering algorithm gathers datapoints, which have similar altitudes and outputs mean download speed and upload speed.
    
    
<img width="345" alt="Screen Shot 2022-05-04 at 6 18 33 PM" src="https://user-images.githubusercontent.com/74872384/166834720-54570567-8fbe-4533-8d1c-0d40d23c23f1.png">


### Pre-clustered Data

![https://user-images.githubusercontent.com/60190424/165848978-860167fc-67c1-45ff-bd38-24f603f8e09e.PNG](https://user-images.githubusercontent.com/60190424/165848978-860167fc-67c1-45ff-bd38-24f603f8e09e.PNG)

### Clustered Data

![https://user-images.githubusercontent.com/60190424/165849086-109d875b-8e4b-4a2b-b696-1221558944c7.PNG](https://user-images.githubusercontent.com/60190424/165849086-109d875b-8e4b-4a2b-b696-1221558944c7.PNG)

## 4. K Neighbors Regressor

The project uses machine learning algorithm of K-Neighbors Regressor for network speed prediction. The model is trained with altitude, latitude and longitude values and outputs download speed and upload speed.

### Parameters

Altitude, Latitude, Longitude

### Produced Output

Download speed, Upload speed

<img width="728" alt="Screen Shot 2022-05-04 at 6 19 08 PM" src="https://user-images.githubusercontent.com/74872384/166834755-6de3dd5f-2d2b-4f41-935a-121865b388f1.png">
→ Linear_Reg.py file

## 5. Hyper parameter tuning cross-validation using GridSearchCV

The K-Neighbors Regressor has various parameters for tuning. The project utilizes GridSearchCV object to find the best parameter that fits our model and our network dataset. While searching for the best parameters, it also conducts 3 cross-validation with the training dataset for hyper parameters validation.
<img width="691" alt="Screen Shot 2022-05-04 at 6 19 42 PM" src="https://user-images.githubusercontent.com/74872384/166834825-7879e2c9-7956-4841-8cdd-d33d62868aa7.png">

## 6. Evaluation of Model

With the best parameters for our model, our project builds the best K-Neighbors Regressor model that fits our dataset. Then, the model is evaluated with the test dataset and various evaluation metrics (Mean Absolute Error, Mean Square Error, Root Mean Square Error, R-squared score ("Accuracy"))

<img width="925" alt="Screen Shot 2022-05-04 at 6 20 12 PM" src="https://user-images.githubusercontent.com/74872384/166834880-f6fb396e-520b-4984-b7bc-92dd40944dea.png">


Mean Absolute Error, Mean Square Error, Root Mean Square Error, R-squared score ("Accuracy")

![https://user-images.githubusercontent.com/60190424/165849944-03a0879c-6705-4d79-bf05-14cfae1c5ad2.PNG](https://user-images.githubusercontent.com/60190424/165849944-03a0879c-6705-4d79-bf05-14cfae1c5ad2.PNG)

## 7. Requirements

`pandas==1.4.2 numpy==1.22.3 scipy==1.1.0 joblib==0.11 threadpoolctl==2.0.0 cython==0.29.24 matplotlib==2.2.3 scikit-image==0.14.5 seaborn==0.9.0 memory_profiler==0.57.0 pytest==5.0.1 pytest-cov==2.9.0 flake8==3.8.2 mypy==0.770 pyamg==4.0.0 sphinx==4.0.1 sphinx-gallery==0.7.0 numpydoc==1.0.0 Pillow==7.1.2 sphinx-prompt==1.3.0 sphinxext-opengraph==0.4.2 scikit-learn==0.24`

# Mobile Application

Our data collection mobile application is written in Kotlin and uses the Ookla Speedtest SDK to automate the speed testing process for data collection.  There are options to continuously run tests every 10-20 seconds, even when the application is minimized.  This process greatly reduces the time it takes to assemble data and allows for use even when separated from the mobile device, such as when it is being flown by a drone in the air.

build.gradle version should be under 

```
compileSdkVersion 31
dependencies {
    implementation fileTree(dir: 'libs', include: ['*.jar'])
    implementation 'com.karumi:dexter:6.2.2'
    implementation "org.jetbrains.kotlin:kotlin-stdlib-jdk7:$kotlin_version"
    implementation "org.jetbrains.kotlinx:kotlinx-serialization-json:1.0.1"
    implementation 'androidx.appcompat:appcompat:1.1.0'
    implementation 'androidx.core:core-ktx:1.2.0'
    implementation 'androidx.constraintlayout:constraintlayout:1.1.3'
    implementation 'com.android.support:support-annotations:28.0.0'
    implementation 'com.android.support:multidex:1.0.2'
    implementation 'com.tzx.json:jsonhandleview:1.2.2'
    implementation 'com.android.support:support-compat:28.0.0'
    implementation 'com.android.support:design:28.0.0'
    implementation platform('com.google.firebase:firebase-bom:29.1.0')
    implementation 'com.google.firebase:firebase-analytics-ktx'
    implementation 'com.google.firebase:firebase-database-ktx:19.7.0'
    implementation 'com.google.firebase:firebase-firestore-ktx:22.1.2'
    implementation 'com.google.android.gms:play-services-maps:18.0.2'
    implementation 'com.google.android.gms:play-services-location:19.0.1'

    testImplementation 'junit:junit:4.12'
    androidTestImplementation 'androidx.test.ext:junit:1.1.1'
    androidTestImplementation 'androidx.test.espresso:espresso-core:3.2.0'

    if (findProject(':sdk') != null) {
        implementation project(":sdk")
    } else {
        implementation 'com.ookla.speedtest.sdk:speedtest-sdk:2.0.0.100'
    }
```

## 1. Installation <br />

The source code for this will be found in the "master" branch.

This Phone app uses the Android studio buildup with js, kotlin, gradle, and java

To install this app you have to download it Please follow the following steps

First, Download android studio and the mobileapplication branch and the OOKLA sdk file (is not uploadable)

Please, include the speedtest-sdk-android in the  mobileapplication

In the google_maps_api.xml file, replace the exclamation mark (!) symbols located on lines 23 with your Google api keys

In the MainActivity.kt file, replace the exclamation mark (!) symbols located on lines 43, 44 with your OOKLA SDK keys

In the MapsActivity.kt file, replace the exclamation mark (!) symbols located on lines 43, 44, 45 with your OOKLA SDK configuration

Lastly, build up the app then the phone app should be functioning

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

[https://youtu.be/IevLD48jODc](https://youtu.be/IevLD48jODc)

![https://github.com/Charlieletscode/AtntBlueTeamApp/blob/master/Untitled.png](https://github.com/Charlieletscode/AtntBlueTeamApp/blob/master/Untitled.png)

# Web Application

The purpose of our website is to provide insight to our project.

Our website visualizes collected data, gives network speed predictions and provides background information about both the team and the project.

## 1. Flow Chart
<img width="531" alt="Screen Shot 2022-05-04 at 6 54 56 PM" src="https://user-images.githubusercontent.com/56105708/166843535-9533778e-b23b-4d8f-831f-6af3a4cc2710.png">

Because our web app uses the Flask framework, we are able to connect Python files with HTML files along with JavaScript files. 

With that being said, as pictured on our flow chart above, the main file that renders the HTML templates is named main.py.

This is also where the main file loads in a the machine learning model from the predict.py file. 

There are three HTML templates: index.html (home page), pred.html (prediction map page accessible from home page) and visual.html (data visualization page accessible from home page).

These HTML templates make use of files stored in the /static directory which contains other sub directories.

These sub directories include the img, fonts, css and js.

The source/js sub directory includes index.js (used to load and process interactions with prediction map page), main.js and plugins.js.

## 2. Installation

The source code for this will be found in the "flaskapp" branch.

This web app uses the Flask framework and includes files written in Python, Javascript, HTML and CSS.

In addition to the above, there are necessary modules used in Python that should be installed along with **flask** itself: **numpy, pandas and sklearn**.

Each can be installed by running:

```
pip install _modulename_

```

Prior to running the website, an up-to-date machine learning model must be created in the form of a "pickle", a Python serializable object.

This model is built upon an existing dataset (results.csv) and can be generated by running the prediction file as below:

```
python predict.py

```

Last but not least, a Google Maps API key must be entered for full functionality.

In the pred.html file (lines 91-93), an individual key (obtained for free by Google Cloud) must be entered. This can be done by editing the following lines as such:

```
<script
        src="<https://maps.googleapis.com/maps/api/js?key=YOURAPIKEY&callback=initMap&v=weekly>">
</script>

```

Finally, the website can be opened by running:

```
python -m flask run

```

The website will run locally, which can be opened by doing a CTRL+click on the link displayed in terminal.

## 3. Prediction Map

In the prediction map page, you will find an interactive map.

The machine learning model will predict the network speeds (both download and upload) based on a specified altitude, latitude and longitude.

Altitude can be specified through the textbox above the map (if input is invalid or empty, an altitude of zero is assumed)

Latitude and longitude is specified by clicking anywhere on the map, which will immediately display the prediction.

<img width="650" src="[https://user-images.githubusercontent.com/56105708/165880453-9a0b72ca-5c91-44f8-991a-776e0282c323.PNG](https://user-images.githubusercontent.com/56105708/165880453-9a0b72ca-5c91-44f8-991a-776e0282c323.PNG)">

## 4. Data Visualization

The Data Visualization page is meant to be a tool for viewing collected data and comparing effects of location and altitude on 5G connection speeds.  These visualization tools are based on data collected using our mobile application and was created using Python's Plotly library.  The Plotly platform allows for online hosting of created plots based on collected data.  It will automatically update as new data points are added to the platform.  Changes are reflected on web application.

This section contains a 2D map with a heatmap of connection speeds that can be navigated by clicking and dragging on the map.  The scroll wheel can also be used to zoom in on various sections and points of interest.

![https://user-images.githubusercontent.com/56003386/166082387-7bf3add6-eded-48dd-93c2-00dda37990d2.png](https://user-images.githubusercontent.com/56003386/166082387-7bf3add6-eded-48dd-93c2-00dda37990d2.png)
|:--:|
| *Heatmap with part of Boston University's West Campus* |

There is a 3D plot based off of latitude, longitude and altitude for comparing the connection speeds as altitude increases.  This can be navigated similarly to the heatmap.

![https://user-images.githubusercontent.com/56003386/166082629-506c52f7-19b2-43ba-badb-51e6f7976539.png](https://user-images.githubusercontent.com/56003386/166082629-506c52f7-19b2-43ba-badb-51e6f7976539.png)
|:--:|
| *3D plot of Boston University's Student Village 2 building* |

![6ede7f6c8ff9395db03d7dbd254b76de](https://user-images.githubusercontent.com/56003386/166866965-dc868aa7-a82c-43da-802a-8f4626c68c56.png)
|:--:|
| *Plotly online platform for hosting interactive plots* |

