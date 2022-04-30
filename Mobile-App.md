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
