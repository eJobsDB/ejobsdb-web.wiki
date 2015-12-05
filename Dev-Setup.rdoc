---------------------------------------------------
for following error:

[Error: Please install Android target: "android-22".

Hint: Open the SDK manager by running: C:\Dev\Tools\Android\sdk\tools\android.BAT
You will require:
1. "SDK Platform" for android-22
2. "Android SDK Platform-tools (latest)
3. "Android SDK Build-tools" (latest)]

---------------------------------------------------
check available sdk targets:
android list targets

---------------------------------------------------
I just had the same problem. I had to change the target:

# Project target.
target=android-22

This should be done in two files:
myApp/platforms/android/project.properties 
myApp/platforms/android/CordovaLib/project.properties

Also the manifest should be updated:
<uses-sdk android:minSdkVersion="14" android:targetSdkVersion="22" />

---------------------------------------------------
Your Ionic project is ready to go! Some quick tips:

 * cd into your project: $ cd myApp
 * Setup this project to use Sass: ionic setup sass
 * Develop in the browser with live reload: ionic serve
 * Build your app: ionic build <PLATFORM>
 * Simulate your app: ionic emulate <PLATFORM>
 * Run your app on a device: ionic run <PLATFORM>
 * Package an app using Ionic package service: ionic package <MODE> <PLATFORM>

---------------------------------------------------
BUILD SUCCESSFUL

Total time: 2 mins 35.094 secs
Built the following apk(s):
    C:\Dev\CordovaProject\myApp\platforms\android\build\outputs\apk\android-debug.apk
