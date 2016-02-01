# Welcome to the ComputerSetup wiki!

## Requirements
This application requires .NET 4.5.1. Most computers running Windows 7 or later will have this already installed.
If not you can download it from [Microsoft's .NET 4.5.1 Page](https://www.microsoft.com/en-us/download/details.aspx?id=40779).
You are welcome to change the target version of .NET yourself if you download the source code and open it in Visual Studio.

## Download
Click the following link to download the current release of ComputerSetup.

[ComputerSetup Current Release](https://github.com/jhale85446/ComputerSetup/blob/master/ComputerSetup/bin/Release/ComputerSetup.exe)

## Installation
This application is built to be a stand alone .exe file. It is designed to run on a USB thumb drive, a network drive, etc and doesn't need to be "installed", but it will need to be setup as follows:

1. Place ComputerSetup.exe in its own (preferably empty) directory on a USB thumb drive or network drive.
2. Run ComputerSetup.exe. It will look for the two directories and two setup files that it needs, not finding them it will ask if you want them created.
3. Click "Yes" on all four of the prompts. The program will create two directories "Applications" and "Links", and two files "basic_setup.txt" and "post_setup.txt" in the program's home directory.
4. Exit the application once it starts up and begin configuration.

Note: Since the word "Setup" is in the name of this application, sometime Windows may say something like "ComputerSetup may not have installed correctly..." Just click "It Installed Correctly" or a corresponding button.

## Configuration
[Visit the Configuration Wiki Pages](https://github.com/jhale85446/ComputerSetup/wiki/Configuration-Overview)

## Using ComputerSetup
[Visit the Using ComputerSetup Wiki Pages](https://github.com/jhale85446/ComputerSetup/wiki/Using-ComputerSetup)
