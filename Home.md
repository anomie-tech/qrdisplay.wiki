# Quick build instructions:


## Step 1) Install Android Studio
If you don't have it already. Instructions are [here](https://developer.android.com/studio/install)

## Step 2) Start a new project
With an empty activity... 
![new project](http://www.anomie.tech/media/qr-build-step1.png)

## Step 3) Configure project
Use same settings as these... 
![configure](http://www.anomie.tech/media/qr-build-step2.png)

## Step 4) Import library via gradle
Now using [this](https://github.com/androidmads/QRGenerator) library (still zxing-based). Remember to Sync after saving these two lines.
![install library](http://www.anomie.tech/media/qr-build-step3.png)

## Step 5) Replace the layout xml
Very basic activity_main.xml file.. 
![layout](http://www.anomie.tech/media/qr-build-step4.png)

## Step 6) Replace the main java file
If you kept all of the above the same, should be able to just copy it over the default. Best not to look at the ugly code... 
![main code](http://www.anomie.tech/media/qr-build-step5.png)

## Step 7) Build!
If you connected your phone via USB and set the developer options right, it should side load.
