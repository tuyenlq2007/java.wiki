
***
# Install android sdk: 

## http://spring.io/guides/gs/android/

cd C:\Users\tuyen.lq\AppData\Local\Android\android-sdk\tools

## Installing the Android Development Environment

# Using Android 4.2.2 android-17

This guide describes how to install the Android developer environment.

## What you’ll build

You’ll learn how to install the tools needed to build Android applications. If necessary, you’ll create an Android virtual device (AVD).

## What you’ll need
•	About 15 minutes
•	A favorite text editor or IDE
•	JDK 7 or later

## Set up the Android development environment

Before you can build Android applications, you must install the Android SDK. Installing the Android SDK also installs the AVD Manager, a graphical user interface for creating and managing Android Virtual Devices (AVDs).

1.	From the Android web site, download the correct version of the Android SDK for your operating system.

2.	Unzip the archive to a location of your choosing. For example, on Linux or Mac, you can place it in the root of your user directory. See the Android Developers web site for additional installation details.

3.	Configure the ANDROID_HOME environment variable based on the location of the Android SDK. 
Additionally, consider adding ANDROID_HOME/tools, and ANDROID_HOME/platform-tools to your PATH.

**Mac OS X **

export ANDROID_HOME=/<installation location>/android-sdk-macosx

export PATH=${PATH}:$ANDROID_HOME/tools:$ANDROID_HOME/platform-tools

**Linux** 

export ANDROID_HOME=/<installation location>/android-sdk-linux

export PATH=${PATH}:$ANDROID_HOME/tools:$ANDROID_HOME/platform-tools

**Windows** 

set ANDROID_HOME=C:\<installation location>\android-sdk-windows

set PATH=%PATH%;%ANDROID_HOME%\tools;%ANDROID_HOME%\platform-tools

The Android SDK download does not include specific Android platforms. To run the code in this guide, you need to download and install the latest SDK platform. You do this by using the Android SDK and AVD Manager that you installed in the previous section.

1. Open the Android SDK Manager window:

**android**
	If this command does not open the Android SDK Manager, then your path is not configured correctly. 

2. Select the Tools checkbox.

3. Select the checkbox for the latest Android SDK.

4. From the Extras folder, select the checkbox for the Android Support Library.

5. Click the Install packages… button to complete the download and installation.
	You may want to install all the available updates, but be aware it will take longer, as each API level is a large download. 

### If necessary, create an Android virtual device

If you do not have an Android device for testing, you can use an Android virtual device.To do this, you must first install the Android SDK and install the corresponding SDK platforms and packages. See Set up the Android development environment.

This command creates a new AVD named "Default" that is based on Android 5.1, API Level 22:

android create avd --name SampleTest --target android-17 --abi armeabi-v7a

android create avd --name Default --target android-22 --abi armeabi-v7a

Press enter when prompted to create a custom hardware profile.

Android 5.1 is a basic Android platform.

Do you wish to create a custom hardware profile [no]

The AVD is created and the details are displayed.

Created AVD 'Default' based on Android 5.1, ARM (armeabi-v7a) processor,
with the following hardware config:

hw.cpu.model=cortex-a8

hw.lcd.density=240

hw.ramSize=512

vm.heapSize=48

As an alternative you may also use the android GUI tool to create an AVD.

Here is more information about some of the parameters used:

•	--name Name of the new AVD.

•	--target Target ID of the new AVD.

•	--abi The CPU/ABI to use for the AVD.

This command displays a list of available targets. Use these targets to create different AVDs based on different Android versions as appropriate.

android list target

You can see that the target value of "android-22" is associated with Android 5.1. Note the ABIs (CPUs) available for this target ID. 

The command used earlier to create the AVD specified an ARM CPU.

       id: 19 or "android-22"

     Name: Android 5.1

     Type: Platform

API level: 22

 Revision: 1

    Skins: HVGA, QVGA, WQVGA400, WQVGA432, WSVGA, WVGA800 (default), WVGA854, WXGA720, WXGA800, WXGA800-7in
Tag/ABIs : android-tv/armeabi-v7a, android-tv/x86, default/armeabi-v7a, default/x86, default/x86_64

View the list of available AVDs with this command:

android list avd

Here is the AVD that was just created:

    Name: Default

    Path: /Users/{user}/.android/avd/Default.avd

  Target: Android 5.1 (API level 22)

 Tag/ABI: default/armeabi-v7a

    Skin: WVGA800

Verify that the AVD is working:

emulator -avd A41

emulator -avd Default

### Stop

adb kill-server

adb -s emulator-5554 emu kill

### Summary

Congratulations! You have just installed the Android development environment, which can be used with Spring.


# Selendroid

http://www.slideshare.net/vikasthange1/android-automation-testing-with-selendroid

http://seleniummaster.com/sitecontent/index.php/selenium-mobile-test-menu/177-using-selendroid-for-mobile-web-test-automation

# Install emulator

android create avd --name SampleTest --target android-17 --abi armeabi-v7a

Verify that the AVD is working:

emulator -avd SampleTest

Command I use to start my emulator

	emulator -avd A41 -partition-size 200 -no-audio -no-boot-anim

Full script (assumes you have created and started your AVD)

adb shell mount -o remount,rw -t yaffs2 /dev/block/mtdblock0 /system

adb shell chmod 777 /system/app

adb push GoogleLoginService.apk /system/app/.

adb push GoogleServicesFramework.apk /system/app/.

adb push Vending.apk /system/app/.

adb shell rm /system/app/SdkSetup*

Connect internet (through proxy and port)

If you are behind a proxy in the SDK Manager, under Tools -> Options, do NOT configure the proxy settings. When you run from the command line add -http-proxy:

emulator.exe -avd Default -http-proxy 127.0.0.1:9666

http://www.gitshah.com/2011/02/android-fixing-no-internet-connection.html

# install apk

http://www.androidapksfree.com/apk/chrome-44-0-2403-133-240313300-android-4-1-apk-download/

cd C:\Users\tuyen.lq\AppData\Local\Android\android-sdk\tools

adb install ChromePublic.apk


adb -s emulator-5554 install com.android.chrome_47.0.2526.83-252608310_minAPI16(x86)(nodpi).apk

adb -s emulator-5554 install chrome.apk

roi1449114720.apk

adb devices

adb -s emulator-5554 install chrome.apk

adb -s emulator-5556 install selendroid-test-app-0.10.0.apk

# RUN SELENDROID

start selendroid in Emulator (All existing emulators will be started)	

down load 2 apk EmployeeDirectory.apk  va selendroid-test-app-0.10.0.apk ve folder 

cd D:\java\seleandroid

D:

java -jar selendroid-standalone-0.15.0-with-dependencies.jar -aut selendroid-test-app-0.10.0.apk

Start selendroid standalone

java -jar selendroid-standalone-0.15.0-with-dependencies.jar -aut EmployeeDirectory.apk -aut selendroid-test-app-0.10.0.apk

http://localhost:4444/wd/hub/status

Copy2 apk qua C:\Users\tuyen.lq\AppData\Local\Android\android-sdk\tools

Tu open Default device va chay test

run eclipse

`package io.selendroid.demo.nativeui;`

`import io.selendroid.client.SelendroidDriver;`
`import io.selendroid.common.SelendroidCapabilities;`

`import org.openqa.selenium.By;`
`import org.openqa.selenium.WebDriver;`
`import org.openqa.selenium.WebElement;`

`public class Basic {`

	`public static void main(final String[] args) throws Exception {`

		`final WebDriver driver = new SelendroidDriver(new SelendroidCapabilities(`

				`"io.selendroid.testapp:0.10.0"));`

		`final WebElement textField = driver.findElement(By.id("my_text_field"));`

		`textField.sendKeys("Tuyen");`

***

		`driver.quit();`
	`}`
`}`



# Toogle and inspector

C:\Users\tuyen.lq\AppData\Local\Android\android-sdk\tools\uiautomatorviewer.bat

start selendroid in Real device
 

android create avd --name Default --target android-23 --abi armeabi-v7a

adb install selendroid-test-app-0.15.0.apk

adb install GoogleReader_1.1.8.apk

adb install Guru99App.apk

cd D:\java\seleandroid

java -jar selendroid-standalone-0.15.0-with-dependencies.jar -app selendroid-test-app-0.15.0.apk

java -jar selendroid-standalone-0.15.0-with-dependencies.jar -app Guru99App.apk

java -jar selendroid-standalone-0.15.0-with-dependencies.jar -port  5555

http://localhost:4444/wd/hub/status


{"status":0,"value":{"supportedApps":[{"appId":"io.selendroid.androiddriver:0.15.0","mainActivity":"io.selendroid.androiddriver.WebViewActivity","basePackage":"io.selendroid.androiddriver"}],"os":{"arch":"amd64","name":"Windows 7","version":"6.1"},"build":{"browserName":"selendroid","version":"0.15.0"},"supportedDevices":[]}}

 
 
# Testdroid

ctylinhtoan@gmail.com

ctylinhtoan

# calaba

# APPIUM
 
# Dung android emulator > 17

# Java -version

I fixed this issue and am updating this in case someone else runs into this.
All I had to do was add "%SystemRoot%\system32" for Path underneath my system variables. That fixed the problem.

# Code success

`package appium.org;`

`//used to verify if URL is malformed`

`import io.appium.java_client.android.AndroidDriver;`

`import java.net.MalformedURLException;`

`//library used to create URL for the Appium server`

`import java.net.URL;`

`import org.openqa.selenium.remote.DesiredCapabilities;`


`public class TestAppium {`

	`private static AndroidDriver driver;`

	`public static void main(final String[] args) throws MalformedURLException {`
	 
		 
		`DesiredCapabilities capabilities = new DesiredCapabilities();`

		`capabilities.setCapability("deviceName", "SampleTest");`
		
		`// constructor to initialize driver object`

		`driver = new AndroidDriver(new URL("http://127.0.0.1:4723/wd/hub"), capabilities);`
		
		
		`driver.quit();`

	`}`
`}`

# XPATH IS STABLE
 

## Install Chronium

https://paul.kinlan.me/installing-chrome-for-android-on-an-emulator/

download 

http://commondatastorage.googleapis.com/chromium-browser-continuous/index.html?prefix=Android/368885/

## adb install ChromePublic.apk

## adb install ContentShell.apk


## Dung browser, khong dung app

`package appium.org;`

`import io.appium.java_client.android.AndroidDriver;`

`import java.net.MalformedURLException;`

`import java.net.URL;`

`import org.openqa.selenium.remote.CapabilityType;`

`import org.openqa.selenium.remote.DesiredCapabilities;`

`public class TestBrowser {`

	`private static AndroidDriver driver;`

	`public static void main(final String[] args) throws MalformedURLException {`
		 	 
		 
		 `DesiredCapabilities capabilities = new DesiredCapabilities();`

		`//Name of mobile web browser to automate. Should be an empty string if automating an app instead.`

		`//capabilities.setCapability(CapabilityType.BROWSER_NAME, "BROWSER");		 `

		 `capabilities.setCapability(CapabilityType.BROWSER_NAME, "Browser");`

		`//which mobile OS to use: Android, iOS or FirefoxOS`

		`capabilities.setCapability("platformName", "Android");`

		`//Mobile OS version – in this case 4.4 since my device is running Android 4.4.2`

		`//capabilities.setCapability(CapabilityType.VERSION, "4.4");`

		`capabilities.setCapability(CapabilityType.VERSION, "4.2");`

		`//device name – since this is an actual device name is found using ADB`

		`//capabilities.setCapability("deviceName", "111bd508");`

		`capabilities.setCapability("deviceName", "SampleTest");`

	

		`// constructor to initialize driver object`
		`driver = new AndroidDriver(new URL("http://127.0.0.1:4723/wd/hub"), capabilities);`
		
		
		
		`driver.quit();`

	`}`
`}`

# Sample

https://blog.codecentric.de/en/2014/05/android-ui-testing-appium/
 

## Download latest chrome driver: 

http://chromedriver.storage.googleapis.com/index.html?path=2.20/

Replace file chromedriver.exe in

C:\Program Files (x86)\Appium\node_modules\appium\node_modules\appium-chromedriver\chromedriver\win

## error: Failed to start an Appium session, err was: Error: An error occurred (Original error: chrome not reachable

close node.exe

install chrome app to Emulator device

## Cloud

http://www.slideshare.net/bitbar/appium-at-testdroid-cloud

http://toolsqa.com/mobile-automation/appium/locate-element-using-uiautomatorviewer/

http://qaautomationworld.blogspot.com/2014/12/appium-setup-for-android-windows.html

http://appium.io/slate/en/v1.1.0/?ruby#running-your-test-app-with-appium-(ios)

https://university.utest.com/how-to-set-up-your-first-android-automation-project-with-appium/

## How to find appPackage and appActivity for apk file

http://toolsqa.com/mobile-automation/appium/how-to-find-apppackage-and-appactivity-for-apk-file/

I hope you have gone through the tutorial of Lunching Amazon App and must notice the below statement:

capabilities.setCapability(“appPackage”, “in.amazon.mShop.android.shopping”);

capabilities.setCapability(“appActivity”, “com.amazon.mShop.home.HomeActivity”);

While launching an application using Appium, it is required to have the appPackage and appActivity to set the Desired Capabilities. Earlier it used to be a long and tedious task to get these details from the apk file but now there are multiple easy ways to find this information. In this tutorial we will learn different ways to find the app package and app activity.
 
## How to find appPackage and appActivity for APK file?

The best and the easiest way to find the appPackage and appActvity is from the Appium itself. Before that you need to start your Appium client, if you are not following through the complete tutorial, you will find the steps to install Appium Windows client here.

1) Start the Appium client. Below mentioned window will display, Once you started the Appium client.
 
2) Click on the android icon marked above to open the configuration settings.

3) Check the Application Path check box.

4) Click on Choose button to locate your apk file, in this case I have given it Amazon apk.
 
Notice, that Package and Launch Activity is populated with the information.
Note: In case the correct information is not displayed in the Launch Activity field, click on the dropdown to look for the home.Home.Activity. Or if the information is not even there, try using the second way to find the information which is described below.
 
## Finding appPackage and appActivity from Command Line

This is another handy way of getting the apk information but there are few prerequisite to it:

•	Open the app on the device, for which appPackage and appActivity is required.

•	Make sure that the devices is connected to the computer.

•	Andoid SDK should be installed on the system

For this example we will use WhatsApp.

Steps to follow:

1) Open command prompt.

1) Go to Run and type ‘cmd’ for opening the Command Prompt interface.

2) Type ‘adb devices‘ in the window.
 
This will display all the list of android devices attached to your computer. Don’t worry about the name, as it displays the binary name of your device.
 
3) Type ‘adb shell’, to get in to the device.
 
 
4) Now type the below mentioned command to get the information of the WhatsApp apk:
dumpsys window windows | grep -E ‘mCurrentFocus|mFocusedApp’
 
Note: Need to make sure that the WhatsApp application is opened on the device and device is not locked. With this you can open any information and get the info.

Once you type the above command with the application opened on your computer, it will display the aapPackage and aapActivity. For WhatsAppaapPackage is com.whatsapp and the aapActivity is com.whatsapp.HomeActivity.
 
 
### Get the App info using APK Info app

This one also a straight way to get the Apk information. There is an app available in the market called APK Info, which gives the complete information of the system and downloaded Apps installed on the device. To use this it is required to have the APK Info installed on the device.

Steps to follow:

Ii this example we will use SnapDeal app, which is an E-Commerce website in India.

1) Install the below mentioned app on the device from Google store or from other source.
 
Note: There are two with the almost the same name and these both solve our purpose in same way but some how the second app did not work on my device and was getting stuck again and again, so I used the first one there after.
 
2) Left image is of the Snap Deal app. Now open the APK Info app on the device and open the Snapdeal details. Second image is of the APK Info app.
 
Note: Press Snapdeal for few seconds to open the app.
 
3) Before the app information is opened, the APK Info app will display various options to select, simply go with the ‘Detailed Information‘.

In the second image you can notice that the APK Info app has printed the aapPackage name which is com.snapdeal.main and in the third imageaapActivity is printed as com.snapdeal.ui.activity.MainActivity.
 
 
I am sure out of three different ways of finding APK information, one would definitely work for you.

1.	Go to the Appium folder you downloaded earlier and run Appium.exe.

2.	Click on General Settings button (second button) and verify URL you defined in Eclipse matches the server address and port from the Appium app. 
3.	 
4.	Click on Launch Appium Node Server.
 
### Install Chrome on Emulator
