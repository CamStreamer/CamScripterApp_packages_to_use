# Ready to use packages for CamScripter App ACAP application.

## aoa\_counter

Script for reading data from Axis Object Analytics. Script pushes the current or cumulative AOA scenarios counts into CamOverlay Custom Graphics Widget.

## flowmeter

Script for Rasberry Pi. The script can measure water flow and display it in the camera image. More [here](https://support.camstreamer.com/hc/en-us/articles/4408071906577-Flow-Meter-integration).

## htmlOverlay

Script for Rasberry Pi. The script can convert web pages to PNG and send them to the camera image.

## k3ProSensor

Script for Rasberry Pi. The script can measure temperature from the K3Pro wall thermometer and display it in the camera image. More [here](https://support.camstreamer.com/hc/en-us/articles/4408073165073-Wall-thermometer-integration).

## temper1fSensor

Script designed for Rasberry Pi and Axis devices with USB (e.g. D3110). The script can measure temperature from the TEMPer1f thermometer, display it in the camera image, send data to Axis Camera Station, and generate Axis Events directly in Axis Engine Rule. Read more [here](https://support.camstreamer.com/hc/en-us/articles/9690692956957-USB-thermometer-data-in-video-events-triggering-to-VMS-using-AXIS-D3110-Connectivity-Hub).

## graphicsForAxisEvents

A script for Axis devices and Raspberry Pi that allows you to turn on and o

## licensePlateReader

Script for Axis devices and Rasberry Pi generating graphics containing license plates taken from the application AXIS License Plate Verifier. Read more [here](https://support.camstreamer.com/hc/en-us/articles/8093672552465-License-Plates-Integration).

## positionBasedImage

Script for Axis devices and Raspberry Pi that allows displaying the camera position on Google Maps in the camera image. The script works with [SmartFlex](https://www.advantech.com/en/products/cellular-routers-and-gateways/sub_d608fb78-59ab-4928-bb66-1f2347947019) modems.

## aqi\_app

Script for Axis devices and Rasberry Pi generating an air quality widget taken from https://aqicn.org into the camera image. More [here](https://support.camstreamer.com/hc/en-us/articles/360018803378-How-to-set-up-integration-of-World-Air-Quality-Index).

## axisAirQualitySensor

Script for Axis devices and Rasberry Pi generating an air quality widget which integrates data from the AXIS D6210/D6310 Air Quality Sensor and displays it in the
camera image via the CamOverlay App.

## camOverlayRemoteControl

A script for Axis devices and Raspberry Pi that allows updating texts in the CamOverlay App via integration with Google Sheets.

## camSwitcherVMD

A script for Axis devices and Raspberry Pi that allows automatic switching between 2 cameras in the CamSwitcher App based on data from the Axis Video Motion Detection 4 app installed on both cameras.

## cameraRemoteAPI

A script for Axis and Raspberry Pi devices that allows you to send API requests from a local device via integration with Google Sheets.

## clockAnalog

Test script for Axis devices and Rasberry Pi with generating analog clock into the camera image.

## clockDigital

Test script for Axis devices and Rasberry Pi with generating digital clock into the camera image.

## doorController

Script for Axis devices and Rasberry Pi to display photos of users authorized to open doors using AXIS A1001 Network Door Controller. More [here](https://support.camstreamer.com/hc/en-us/articles/360010513877-Integration-with-AXIS-A1001-Network-Door-Controller).

## hardwario

Script for Axis devices and Rasberry Pi that reads data from the Chester IoT Hub and displays it in the camera image (temperature, humidity, and temperature). More [here](https://support.camstreamer.com/hc/en-us/articles/4403345647121-CamScripter-App-Integration-with-CHESTER-IoT-Hub-Shows-Data-in-a-Live-Stream).

## lutron\_luxmeter\_integration\_1\_0\_1

Integration of Luxmeter Lutron LX 1180.

## mettlerToledoPlugin\_1\_0\_2

Script for Axis devices and Raspberry Pi that allows displaying of the weighing results from MettlerTolledo SICS protocol scales in the camera image and sends the measurement results to the Axis Camera Station.

## papago\_temperature\_1\_0\_0

Script that reads the temperature from the selected sensor on the PAPAGO 2TH ETH device.

## teltonikaMonitor

This script displays the current status of Teltonika routers - mobile connection status and type, number of active SIM cards, active network ports, and current GPS position. The script can also be set to display a Google map with the current position.

In addition, the package can download data from AccuWeather based on the current GPS position and send the data to the image (location name, temperature, wind speed and humidity). You need to have your own AccuWeather API key.

## twitter-statuses

Test application for Axis devices to integrate with Twitter.

## videoCheckpoint

Script designed for Raspberry Pi and Axis devices with USB (e.g., D3110). A solution for retail, warehousing, and manufacturing clients to retrieve barcode scanner data, overlay it on a video stream, and upload media content to FTP or Google Drive, or send events to Axis Camera Station, Genetec VMS, and Milestone VMS.

## weatherflow\_app

Script for Axis devices and Rasberry Pi that allows displaying weather measured by WeatherFlow weather stations in the camera image.

## weighingScaleIntegration

Script for Axis devices and Rasberry Pi that allows to display of weighing results in the image from the G\&G E6000YA scale which is connected via Lantronix or PUSR USR-TCP232-302 serial converter to the network. The script can also send the measured results to the Axis Camera Station. More [here](https://support.camstreamer.com/hc/en-us/articles/4417474957969-Electronic-scale-data-integration-with-Lantronix-and-Axis-Camera-Station).

## rssReader

Script for Axis devices and Raspberry Pi that reads RSS/Atom feeds and pushes article titles or descriptions to the CamOverlay App Infoticker or Custom Graphics widget. The script supports RSS 2.0, Atom, and RSS 1.0 (RDF) feed formats with automatic redirect handling.


## streamFailover

Script for Axis devices that keeps a live stream (e.g. YouTube) running when the primary camera goes offline. The package runs on a backup camera and checks the primary camera through the CamStreamer cloud. When the primary camera is unavailable, it starts a prepared backup stream in the CamStreamer App (with the same stream key, e.g. with "Camera is offline" graphics), and stops it again once the primary camera is back. Optionally, a specific stream on the primary camera can be required to be running. Source code [here](https://github.com/CamStreamer/CamScripterApp_examples/tree/master/streamFailover).
