# Robot Framework is a generic open source test automation framework
https://blog.codecentric.de/en/2012/04/robot-framework-tutorial-a-complete-example/

Selenium2Library is one of the many test libraries that can be used with it
# Installation instructions
https://github.com/robotframework/robotframework/blob/master/INSTALL.rst

## Python installation

python-2.7.11.msi

install to C:\Python27

Set env PATH = %PATH%;%SystemRoot%\system32;%JAVA_HOME%\bin;%ANDROID_HOME%\tools;%ANDROID_HOME%\platform-tools;%ANDROID_HOME%\platforms;C:\Python27;C:\Python27\Scripts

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

### Install wxPython

On Windows you can download an appropriate installer from wxPython download page. For more information about the installation see http://wxpython.org pages in general.

## Executing Ride

After a successful installation RIDE can be started from the command line by running ride.py. 

## Executing Quick Start Testcase

https://robotframework.googlecode.com/svn/trunk/doc/quickstart/quickstart.html#id8

This Quick Start Guide also acts as an executable demo. To run it, open a command shell, cd to the directory where this file is, and type the following command at the command line:

pybot quickstart.html

**pybot quickstart.rst**


## Sample TestCase

###quickstart.rst


`Test cases`
`==========`

`First test cases`
`----------------`

`Robot Framework test cases are created using a simple tabular syntax. For example the following table has two tests:`

   `* User can create an account and log in`
   `* User cannot log in with bad password`

`.. table:: `
   `:class: example`

   `=====================================  =================================  ==============  ==============`
               `Test Case                                Action                  Argument        Argument`
   `=====================================  =================================  ==============  ==============`
   `User can create an account and log in  Create Valid User                  fred            P4ssw0rd`
   `=====================================  =================================  ==============  ==============`

`Library keywords`
`----------------`
`.. table:: `
   `:class: example`

   `===============  ========================`
       `Setting                Value`
   `===============  ========================`
   `Library          OperatingSystem`
   `Library          testlibs/LoginLibrary.py`
   `===============  ========================`
   
`User-defined keywords`
`---------------------`

`One of the most powerful features of Robot Framework is the ability to`
`easily create new higher-level keywords from other keywords. The`
`syntax for creating these so called *user-defined keywords*, or *user`
`keywords* for short, is similar to the syntax that is used for`
`creating test cases. All the higher-level keywords needed in previous`
`test cases are created in the *keyword table* below.`

`.. table:: `
   `:class: example`

   `===============================================  =================================  ==============================  ================`
                   `Keyword                                         Action                          Argument                Argument`
   `===============================================  =================================  ==============================  ================`
   `Create valid user                                [Arguments]                        ${username}                     ${password}`
   `\                                                Create user                        ${username}                     ${password}`
   `\                                                Status should be                   SUCCESS                         \`
   `\                                                \                                  \                               \`
   `===============================================  =================================  ==============================  ================`


###C:\Python27\quickstart\testlibs\LoginLibrary.py

`import os`
`import sys`
`import subprocess`


`class LoginLibrary:`

    `def __init__(self):`
        `self._sut_path = os.path.join(os.path.dirname(__file__),`
                                      `'..', 'sut', 'login.py')`
        `self._status = ''`

    `def create_user(self, username, password):`
        `self._status = 'SUCCESS'`

    `def status_should_be(self, expected_status):`
        `if expected_status != self._status:`
            `raise AssertionError("Expected status to be '%s' but was '%s'"`
                                  `% (expected_status, self._status))`

## Executing Robot Framework


**C:\Python34\QuickStartGuide-1.0\QuickStartGuide-1.0>robot QuickStart.rst**

https://github.com/robotframework/QuickStartGuide/blob/master/QuickStart.rst

https://github.com/robotframework/QuickStartGuide/releases

http://robotframework.org/QuickStartGuide/log.html
 
## Jython installation

Jython is an implementation of Python for the JVM.

Jython takes the Python programming language syntax and enables it to run on the Java platform. This allows seamless integration with the use of Java libraries and other Java-based applications. The Jython project strives to make all Python modules run on the JVM, but there are a few differences between the implementations. Perhaps the major difference between the two implementations is that Jython does not work with C extensions. Therefore, most of the Python modules will run without changes under Jython, but if they use C extensions then they will probably not work. Likewise, Jython code works with Java but CPython does not. Jython code should run seamlessly under CPython unless it contains Java integration.