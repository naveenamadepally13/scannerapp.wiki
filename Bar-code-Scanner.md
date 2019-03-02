# Lab 4 Assignment

### Team: 3-2

### Team Members:

**Name**: Neha Navgale **Class ID**: 19

**Name**: Naveena Madepally **Class ID**: 17

### Assignment Objective:

The purpose of this assignment is to develop a ionic application which have login, registration and a page which scan the barcodes.
### Languages Used:

HTML, CSS, Typescript

### Tool Used: 

WebStorm, GitHub, Ionic Lab, Android Studio, Google Firebase

### Framework Used:

Ionic 4,Angular 7

### Introduction:

This application will have barcode scanning feature. The application will first ask user to register and login in to the application with registered username and password. After login the user will be navigated to home page where he can he can scan the barcodes and get the results.

### Design/Implementation:

**Develop Ionic Application:**

In order to create a Ionic Application we have followed below steps:
1. Create ionic project using command: **ionic start ionicApplication tabs**.
2. Created new pages using command: **ionic generate page login**. 
3. Navigate to project directory: **cd ionicApplication**
6. In order to run the ionic project on browser run the command: ionic serve. It will build the app and will start the web server on port 4200. To open the application on browser we used URL: http://localhost:4200/
7. In order to run the app in emulator run below commands:

   **ionic cordova platform add android**

   **ionic build android**

   **ionic cordova run android**

8. Barcode scanning requires camera feature. So the app has to be installed on the mobile too.

9. For storing the data google firebase is used. Installed goggle firebase by running the below commands:
   **npm install firebase  angularfire2 --save**

We have created an account on Firebase and from Firebase console we get the configurations with registered API key. These configurations are added in **app.module.ts** file in const config{} object.
It is initialized in app.module.ts file as follows **AngularFireModule.initializeApp(config)]**

**UI Design:**

The application is divide into 3 main pages: 

**1. Register:**

This is the page where user has to create the account. Once user entered all the required details and click on Register button, all his/her details will be saved in in google Firebase real time database and user will be redirected to login page.

<img src="https://github.com/naveenamadepally13/scannerapp/blob/master/Screenshots/Registration.png" width="300" height="500">

**2. Login**

This is the landing page of the app, where we have an option to register if it is a new user. If the user is already registered the user can login with the registered user name and password. We are using the google Firebase for authenticating the logged in details. Once user enters correct user name and password he will be redirected to scanner page. 

<img src="https://github.com/naveenamadepally13/scannerapp/blob/master/Screenshots/Login.png" width="300" height="500">

**3. Scanner Page:**

Once the user logs in it redirects to scanner page. In this page we have used Ionic cordova barcode scanner plugin. This will let the users to scan the barcodes and display the data in it.

Installed barcode plugin using **npm install --save @ionic-native/barcode-scanner**.

Imported it in app.module.ts and scanner.page.ts as **import { BarcodeScanner } from '@ionic-native/barcode-scanner'**

Below is the scanner page image.

<img src="https://github.com/naveenamadepally13/scannerapp/blob/master/Screenshots/scanner.png" width="300" height="500">

**Firebase:**

Firebase Config:

![config](https://github.com/naveenamadepally13/scannerapp/blob/master/Screenshots/config.png)

Real time database:

![firebase](https://github.com/naveenamadepally13/scannerapp/blob/master/Screenshots/firebase.png)
![firebase](https://github.com/naveenamadepally13/scannerapp/blob/master/Screenshots/firebase2.png)

**Type Script Code:**

**Login Page:**

![Login](https://github.com/naveenamadepally13/scannerapp/blob/master/Screenshots/login_ts.png)

![Login2](https://github.com/naveenamadepally13/scannerapp/blob/master/Screenshots/login_ts2.png)

**Registration Page:**

![Registration1](https://github.com/naveenamadepally13/scannerapp/blob/master/Screenshots/registration_ts2.png)

![Registration2](https://github.com/naveenamadepally13/scannerapp/blob/master/Screenshots/registration_ts2.png)

**Scanner Page:**

![Scanner1](https://github.com/naveenamadepally13/scannerapp/blob/master/Screenshots/scanner_ts.png)

**HTML Code**

**Login Page:**

![Login](https://github.com/naveenamadepally13/scannerapp/blob/master/Screenshots/login_html.png)
![css](https://github.com/naveenamadepally13/scannerapp/blob/master/Screenshots/login_css.png)

**Registration Page:**

![html](https://github.com/naveenamadepally13/scannerapp/blob/master/Screenshots/registration_html.png)
![css](https://github.com/naveenamadepally13/scannerapp/blob/master/Screenshots/registration_css.png)

**Scanner Page:**

![scanner](https://github.com/naveenamadepally13/scannerapp/blob/master/Screenshots/scanner_html.png)

![css](https://github.com/naveenamadepally13/scannerapp/blob/master/Screenshots/scanner_css.png)

**Input:**

<img src="https://github.com/naveenamadepally13/scannerapp/blob/master/Screenshots/input.png" width="300" height="500">

**Output:**

<img src="https://github.com/naveenamadepally13/scannerapp/blob/master/Screenshots/Output.png" width="300" height="500">

**Validation:**

Following are the validations added in the application

<img src="https://github.com/naveenamadepally13/scannerapp/blob/master/Screenshots/validation1.png" width="300" height="500">

<img src="https://github.com/naveenamadepally13/scannerapp/blob/master/Screenshots/validation2.png" width="300" height="500">

<img src="https://github.com/naveenamadepally13/scannerapp/blob/master/Screenshots/validation3.png" width="300" height="500">

**Contribution**

**Naveena Madepally -17**

1.Setup the ionic project.

2.Created scanner page and implemented ionic cordova barcode plugin.

3.Saving and retrieving the barcode results using firebase.

4.Documentation.

**Neha Navgale - 19**

1.Created and implemented login and registration pages.

2.Added firebase configuration.

3.Saving registration details in firebase.

4.Validating logged in user with firebase.

6.Created service to store loggedin user's details.

5.Documentation.

**Conclusion:**

While working on this assignment we learned a lot about ionic app, mobile app development and data storage in Firebase
