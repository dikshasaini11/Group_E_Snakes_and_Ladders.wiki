#  **Developer guide**
*  File and Folder Structure Organization 
* 1.	bin: This folder has executable and data file for the Payroll system one input file: 
* a)	


* 2.	doc: It contains all the documents for the project.
* a) 
* b)
* c)	user_manual.docs
* d)	developer_guide.docs

* 3.	external_files: This folder contains four extra header files.
*         Snakesandladders .dat
* a)      Save.dat
* b)      Data.dat
* c)      Data1.dat

* 4.	obj: This folder has all the object files generated using make file. 


* 5.	include: It contains all the header files included in the project.
* a)	include stdio.h
* b)	include dos.h
* c)	include Windows.h
* d)	include string.h
* e)	include stdio.h
* f)	include termios.h
* g)	include Mmsystem.h


* 6.	lib: It has following dll files:
*         There is no lib file for this project.

* 7.	src: It has following .c files:
*         snakesladders.c
* 8.	test: It has following files:
* a)	test.c
* b)	test.txt

# **usermanual:**
                                          Installing Cygwin, GCC
Windows – Installation
1) Visit http://www.cygwin.com/.
2) Look for the section "Installing Cygwin" and select the appropriate version (32 bit or 64 bit) for your PC. 
3) Download the setup file chosen. Based on the OS version we will get a file named setup-x86_64.exe (64-bit installation) or setup-x86.exe (32-bit installation).
4) Execute setup-x86_64.exe (64-bit installation) or setup-x86.exe (32-bit installation) and click on “Next >”. We will see the welcome screen.
5) Select option to setup from internet and click next.
6) Choose path to download.
7) Select the option “Use System Proxy Setting” and click on Next.
8) Choose download site.
9) Cygwin will start the installation process.The window will appear.
10) When we get this window, if we click on“All”,we will see all the existing packages. Donotchooseanything;simplyclickNext leaving everythingas default.This will install the default tools and libraries.
11) Click on “Next>”
12) The progress window below will appear.
13) Once the installation finishes, select the option “Create icon on Desktop” to easily access the Cygwin terminal. Click on“Finish”
14) Once the installation finishes, if we open the cygwin64 folder, it should have some content.
15) Openthewindowsterminal(CommandPrompt;type“cmd”onyourWindowssearch).Type cdc:\cygwin64
For the 64-bit installation, type: Setup-x86_64.exe-q-Pchere-Pwget-Pgcc-g++-Pmake-Pdiffutils-Plibmpfr-devel-Plibgmp-devel-Plibmpc-devel-Pgit(For32-bitinstallation,replacebysetup-x86.exe)
It will install all the necessary libraries and the last version of gcc/g++ compiler.
16) A Progress window will popup while all the required packages along with their dependencies are downloaded and installed.
The installation process will take several minutes.Once the installation process finishes, the window will disappear automatically, and we can close the Command Prompt.
17) Cygwin on your desktop, in administrator mode (right-click) on the desktop icon and select the action“Run as administrator”; we can also use c:\cygwin64 and run the script “cygwin.bat” in Administrator mode).
The skeleton files will be created.
18) Type the following command on the terminal and press “Enter” (in this case, we show an example for user “User” running Cygwin on theDesktop):
wget rawgit.com/transcode-open/apt-cyg/master/apt-cyg
19) press “Enter” install apt-cyg/bin"apt-cyg" is a command in Cygwin like the"sudoapt-get" command in Linux. It is used to install packages, update them, list them, etc.
20) press “Enter” chere-i-tmintty-sbash This will allow us to open a Cygwin bash terminal from any folder in your Windows File Explorer or other applications.
21) press “Enter”. apt-cyg installlibboost-devel
This installs the Boost Library. A progress message will show the installation.
22). Go to C:\cygwin64\lib\gcc\x86_64-pc-cygwin\9.3.0\include to check various libraries or include any library you want for your project in this folder.

**Downloading Game**
1) Install Git (User can use Git bash or any other software of choice to clone the project).
2) Create a new folder for the project.Right Click inside the folder and open a gitbash here. Right Click +” Git Bashhere”.
3) Type the following command in the git terminal:
Git clone  https://github.com/ dikshasaini11/Group_E_Snakes_and_Ladders
OR
Go to the link https://github.com/dikshasaini11/Group_E_Snakes_and_Ladders  and clickon Clone or Download and download the zip folder of the software.
Running snakes and ladders game application:
1) Compiling the project.
a) Open the downloaded folder, open  ..\.
b) Copy path.
c) Open Cygwin64 Terminal, type cd (path) and enter.
d) Type “make” and enter.
If you type bin/./test, you will see test case result in file test result in folder ..\employee_payroll\test
2) After you type bin/./snakes_and_ladders, you will see First screen with Game name 
3) The screen moves to main menu after few seconds, you can see the following options on it.
* If user opt for 1. New Game, the screen for new game will appear.
* If user opts for option yes by typing y, the page asks the user to enter player details. And then player 2 details after pressing enter. After player details, press enter to start playing.
* If user opt for 2. Resume Game, the following screen will appear.
* If user opt for 3. Load Game, the following screen will appear.
* If user opt for 4. New Game, the following screen will appear.

 **All the detailed information of developderguide and usermanual is available in DOC folder.**



