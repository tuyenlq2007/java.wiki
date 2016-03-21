# Robot Framework is a generic open source test automation framework
https://blog.codecentric.de/en/2012/04/robot-framework-tutorial-a-complete-example/

Selenium2Library is one of the many test libraries that can be used with it
# Installation instructions
https://github.com/robotframework/robotframework/blob/master/INSTALL.rst

## Python installation

On most UNIX-like systems such as Linux and OS X you have Python installed by default. If you are on Windows or otherwise need to install Python yourself, a good place to start is http://python.org. There you can download a suitable installer and get more information about the installation process and Python in general.

Robot Framework 3.0 supports Python 2.6, 2.7, 3.3 and newer, but the plan is to drop Python 2.6 support in RF 3.1. If you need to use older versions, Robot Framework 2.5-2.8 support Python 2.5 and Robot Framework 2.0-2.1 support Python 2.3 and 2.4.

On Windows it is recommended to install Python to all users and to run the installer as an administrator. Additionally, environment variable PYTHONCASEOK must not be set.

After installing Python, you probably still want to configure PATH to make Python itself as well as the robot and rebotrunner scripts executable on the command line.

Tip

Latest Python Windows installers allow setting PATH as part of the installation. This is disabled by default, but Add python.exe to Path can be enabled on the Customize Python screen.

## Upgrade pip

python -m pip install --upgrade pip

## Installing pip for Python

Starting from Python 2.7.9, the standard Windows installer by default installs and activates pip. Assuming you also have configured PATH and possibly set https_proxy, you can run pip install robotframework right after Python installation.
Outside Windows and with older Python versions you need to install pip yourself. You may be able to do it using system package managers like Apt or Yum on Linux, but you can always use the manual installation instructions found from the pipproject pages.

If you have multiple Python versions with pip installed, the version that is used when the pip command is executed depends on which pip is first in the PATH.

An alternative is executing the pip module using the selected Python version directly:

**python -m pip install robotframework**

**python3 -m pip install robotframework**


## Installing Docutils -- Python Documentation Utilities

**pip install docutils**

## Install Ride

**pip install robotframework-ride**

## Executing Robot Framework

**C:\Python34\QuickStartGuide-1.0\QuickStartGuide-1.0>robot QuickStart.rst**

https://github.com/robotframework/QuickStartGuide/blob/master/QuickStart.rst

https://github.com/robotframework/QuickStartGuide/releases

http://robotframework.org/QuickStartGuide/log.html
 
## Jython installation

Jython is an implementation of Python for the JVM.

Jython takes the Python programming language syntax and enables it to run on the Java platform. This allows seamless integration with the use of Java libraries and other Java-based applications. The Jython project strives to make all Python modules run on the JVM, but there are a few differences between the implementations. Perhaps the major difference between the two implementations is that Jython does not work with C extensions. Therefore, most of the Python modules will run without changes under Jython, but if they use C extensions then they will probably not work. Likewise, Jython code works with Java but CPython does not. Jython code should run seamlessly under CPython unless it contains Java integration.