# ****HoM Open API (Health On Mobile - Open API)**** #
This is that Web-based Health related Data management Platform.
![](https://github.com/longJ91/HoM_Project/blob/master/image/image_2.PNG)
1. Sensor manager which provides functions to manage multiple real-time health related sensory data.
2. Risk analyzer which provides functions to integrate multiple data and analyze risks from real-time and non real-time data.

## Progress ##
![](https://github.com/longJ91/HoM_Project/blob/master/image/image_3.PNG)
## Collect Data ##
![](https://github.com/longJ91/HoM_Project/blob/master/image/image_4.PNG)
1. Sensor Data</big>
   *  Smart watch (LG G watch)
      - Heart rate (Sampling 1/60Hz) 
      - GPS (every 1 hour) 
      - Step counter (every 30 minutes)
      - Bluetooth communication to mobile phone
   *  Arduino
      - PPG sensor
      - Serial communication

2. Medicla Data
![](https://github.com/longJ91/HoM_Project/blob/master/image/image_6.PNG)
![](https://github.com/longJ91/HoM_Project/blob/master/image/image_5.PNG)
   * Upload EMR(Electronic medical Record) data
      - Defined by medical standards.
      e.g. Demographics, medical history, medication and allergies etc
   * Upload PHR(Personal Health Record) with Web Input form
   * Develop XML data parser to store data in DB
## Sensor Manager ##
![](https://github.com/longJ91/HoM_Project/blob/master/image/image_7.PNG)
   * Main Function
     - Control data collection interval
     - Sensor data processing
     - Send data to server
## Database Desing
   * Electronic Medical Record(EMR)
   * Patient – Doctor relationship
   * Personal Health Record(PHR)
   * Demographics
## Risk Analysis ##
![](https://github.com/longJ91/HoM_Project/blob/master/image/image_8.PNG)
![](https://github.com/longJ91/HoM_Project/blob/master/image/image_9.PNG)
![](https://github.com/longJ91/HoM_Project/blob/master/image/image_10.PNG)
![](https://github.com/longJ91/HoM_Project/blob/master/image/image_11.PNG)
   * Risk analysis from collected each data
     - Visualization of each feature
     - Monitoring rapid change
     - Reference standard table

![](https://github.com/longJ91/HoM_Project/blob/master/image/image_12.PNG)