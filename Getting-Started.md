This page shows how to get started with ADB GUI.

# First: Installation
* Install Java
* Install adb
* Configuring
* Install ADB GUI

1. Install Java 17.0.2 or later <br>
First download Java from Oracle's website:
https://www.java.com/en/download/ <br>
If you are in Ubuntu click the link above or type in this command:
`sudo apt-get install openjdk-17-jre` <br>
2. Install adb <br>
To install adb download adb from the official Android Developers page:
https://developer.android.com/studio/releases/platform-tools#downloads <br>
If you are in Ubuntu click the link above or type in this command:
`sudo apt-get install adb` <br>
3. Configuring <br>
**Note: This step only applies to the Windows version of ADB GUI.** <br>
3a. Put it on the root folder "C:\adb". <br>
3b. Put an environment variable in PATH called "C:\adb". <br>
3c. Restart your computer. <br>
We are getting closer! <br>
4. Install ADB GUI <br>
## Via ZIP file
4a. Click the latest release.<br>
4b. Scroll down and click ADB GUI.zip <br>
4c. The "ADB GUI.zip" is saved to "C:\Users\User\Downloads".  <br>
4d. Extract the contents of the ZIP. <br>
## Via MSI file <br>
As of now, there is also a .msi file you can download. <br>
4e. Click the latest release. <br>
4f. Scroll down and click setup.exe <br>
4g. Double-click the setup.exe <br>
4h. Follow the instructions to install ADB GUI successfully. <br> <br>

Congrats! You successfully know how to install and configure ADB GUI.

# Problems
## Java is not recognized as an internal or external command, operable program, or batch file.
You either did not install Java or have not already configured the environment variable for Java. Reinstall Java and make sure the environment variable in "path" has "C:\Program Files\Java".

# Options
## Launching ADB GUI from File Explorer
Launching ADB GUI from File Explorer does not provide a debugger. This is the most common way to run any program.
## Launching ADB GUI using the cmd
Launching ADB GUI from cmd provides a debugger for the code execution. It also helps me fix problems by submitting a bug report to GitHub.