# Introduction
Today's ICP was related to android studio and creating our first basic android app

# Objectives
## Tasks
* Create a simple login application with the following requirements:
* The main activity should look as shown here.
* Create the "Login" button, the screen should navigate to welcome screen if the login credentials are valid otherwise app should display an appropriate message to the user.
* Create the "Logout" button on the welcome screen.
* When clicking on the "Logout" button, the screen should navigate to login screen.
## Implementation
1. Internet permission was suggested to be enabled for future social logins in AndroidManifest.xml using the below line:
`<uses-permission android:name="android.permission.INTERNET"/>`
2. Created login screen and the main activity and created another activity for the welcome screen
### Login Screen
![](https://github.com/saxena-anshit/WebMobile-2020Summer/blob/master/Mobile/Documentation/ICP8/1.JPG)
### Login Screen - Entering the wrong username or password
![](https://github.com/saxena-anshit/WebMobile-2020Summer/blob/master/Mobile/Documentation/ICP8/2.JPG)
### Welcome Screen - Successfully logging in
![](https://github.com/saxena-anshit/WebMobile-2020Summer/blob/master/Mobile/Documentation/ICP8/3.JPG)
### Login Screen - Successfully logging out
![](https://github.com/saxena-anshit/WebMobile-2020Summer/blob/master/Mobile/Documentation/ICP8/4.JPG)

### Video - https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=f97288c7-60af-4fa4-87ef-abf1014ffd14