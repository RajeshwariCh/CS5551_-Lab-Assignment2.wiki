# Submitted By:
* Sirisha Rella -43
* Rajeshwari Cholleti - 08
__________________________________________________________________________________________________________________________
# Project:
* Android Application for FaceDetector and Camera Feature
* Ionic Application for Bar-Code Scanner, Four Square API , Optical Character Recognition
__________________________________________________________________________________________________________________________
# Objective:
The purpose of this project is to build and android App and ionic App with the following features:
## Android Application:
* Registration and Login with firebase Storage.
* Using Camera android feature.
* Machine Learning API that detects the faces in the image.
## Ionic Application:
* Mashup Services - OCR and fourSquare API.
* Cordova plugin - Barcode.
* Unit testing using Karma and Jasmine.
__________________________________________________________________________________________________________________________
# Android Application:
## Step-1: Registration and Login with firebase Storage.

### createUserWithEmailAndPassword() function to create email id and password in firebase authentication. After registering it navigates to home page.
![](https://github.com/srnk2/CS551_team3_1_labAssignment_2/blob/master/Documentation_Android/firebaseRegCS.PNG)

### signInWithEmailAndPassword() function to check the user credentials in firebase authentication database.
![](https://github.com/srnk2/CS551_team3_1_labAssignment_2/blob/master/Documentation_Android/firebaseSigninCS.PNG)

### Firebase console that stores user authentication details.
![](https://github.com/srnk2/CS551_team3_1_labAssignment_2/blob/master/Documentation_Android/firebaseAuth.PNG)

### Front-end of registration and login page.
![](https://github.com/srnk2/CS551_team3_1_labAssignment_2/blob/master/Documentation_Android/Register_LoginPage.PNG)

## Step-2: Camera feature:

### We are using android.provider.MediaStore.ACTION_IMAGE_CAPTURE and intent activity to capture the image from android application.

![](https://github.com/srnk2/CS551_team3_1_labAssignment_2/blob/master/Documentation_Android/cameraCodeSnippet.PNG)

### After clicking the image it shows up on imageview of the application . Once we click on click image button it takes us to the camera application in android.

![](https://github.com/srnk2/CS551_team3_1_labAssignment_2/blob/master/Documentation_Android/cameraImage.PNG)

## Step-3: Machine Learning KIT for face detection:

### FaceDetector to detect the face. We have put trackingenabled as false because there is no streaming video.

![](https://github.com/srnk2/CS551_team3_1_labAssignment_2/blob/master/Documentation_Android/faceDetectorCS.PNG)

### canvas.drawRoundRect(rectF,2,2,rectPaint) draws the rectangle around the faces in the image.

![](https://github.com/srnk2/CS551_team3_1_labAssignment_2/blob/master/Documentation_Android/canvasFDRectangle.PNG)

### GUI for face detection. Once we click on process button it displays rectangles around the faces in the image.

![](https://github.com/srnk2/CS551_team3_1_labAssignment_2/blob/master/Documentation_Android/facesbefore.PNG)

### canvas rectangle around faces in the image.

![](https://github.com/srnk2/CS551_team3_1_labAssignment_2/blob/master/Documentation_Android/faces.PNG)
________________________________________________________________________________________________________________________
# Ionic Application:


## Step-1: Login and Registration Page

### User is prompted to Registration page if he is a new user , else he will directed to login page. 
![](https://github.com/srnk2/CS551_team3_1_labAssignment_2/blob/master/Documentation_Ionic/Documentation_Ionic/WhatsApp%20Image%202018-10-12%20at%2010.54.21%20PM.jpeg)

![](https://github.com/srnk2/CS551_team3_1_labAssignment_2/blob/master/Documentation_Ionic/Documentation_Ionic/home1.PNG)

![](https://github.com/srnk2/CS551_team3_1_labAssignment_2/blob/master/Documentation_Ionic/Documentation_Ionic/WhatsApp%20Image%202018-10-12%20at%2010.54.21%20PM%20(1).jpeg)

## Step2: User is redirected to FourSquare API. 

### Here the input is City name and Location Type. This will show address of the Location at the given place. 

![](https://github.com/srnk2/CS551_team3_1_labAssignment_2/blob/master/Documentation_Ionic/Documentation_Ionic/search.PNG)

![](https://github.com/srnk2/CS551_team3_1_labAssignment_2/blob/master/Documentation_Ionic/Documentation_Ionic/WhatsApp%20Image%202018-10-12%20at%2010.54.21%20PM%20(2).jpeg)

### Here we made use of FourSquare API
![](https://github.com/srnk2/CS551_team3_1_labAssignment_2/blob/master/Documentation_Ionic/Documentation_Ionic/foursqr.PNG)

## Step3: Here we have a Cordova plugin for QRCode Scanning. We scan the QRCode and return the data.

![](https://github.com/srnk2/CS551_team3_1_labAssignment_2/blob/master/Documentation_Ionic/Documentation_Ionic/barcode.PNG)

![](https://github.com/srnk2/CS551_team3_1_labAssignment_2/blob/master/Documentation_Ionic/Documentation_Ionic/WhatsApp%20Image%202018-10-12%20at%2010.54.21%20PM%20(3).jpeg)
![](https://github.com/srnk2/CS551_team3_1_labAssignment_2/blob/master/Documentation_Ionic/Documentation_Ionic/bar_code.PNG)
 
## Step4: Made use of OCR where , we can scan the sheet and read the information. 

![](https://github.com/srnk2/CS551_team3_1_labAssignment_2/blob/master/Documentation_Ionic/Documentation_Ionic/ocr.PNG)

![](https://github.com/srnk2/CS551_team3_1_labAssignment_2/blob/master/Documentation_Ionic/WhatsApp%20Image%202018-10-12%20at%2010.42.48%20PM%20(1).jpeg)

![](https://github.com/srnk2/CS551_team3_1_labAssignment_2/blob/master/Documentation_Ionic/WhatsApp%20Image%202018-10-12%20at%2010.42.48%20PM%20(2).jpeg)

# Karma / Jasmine:

We have added dependencies and for karma and jasmine in package.json file to run the jasmine unit test cases. We have created a test-config folder where it contains the config files for karma and jasmine. In every component a spec file is created to write the tests. We have written spec files for two components. Below are the images that displays the coverage report.

![](https://github.com/srnk2/CS551_team3_1_labAssignment_2/blob/master/Documentation_Ionic/Karma.JPG)
![](https://github.com/srnk2/CS551_team3_1_labAssignment_2/blob/master/Documentation_Ionic/testcase.JPG)

_________________________________________________________________________________________________________________________

# Video URL:
https://youtu.be/fuhRJ2asOYk

_________________________________________________________________________________________________________________________

# Contribution:
### * Sirish Rella - 43 - Android Application, Wiki, Video.
### * Rajeshwari Cholleti - 08 - Ionic Application, Video, Wiki

_________________________________________________________________________________________________________________________
# References:
* https://www.youtube.com/watch?v=3XxOuvAngU4
* https://developer.android.com/
* https://www.youtube.com/watch?v=0jamhGf-8ww
 

