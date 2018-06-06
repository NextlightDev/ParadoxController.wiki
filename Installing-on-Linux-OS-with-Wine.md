## Installing Wine on Linux OS
For now, the Paradox Controller application doesn't directly work on Linux OS. For this reason, we will use Wine. This program allows you to run Windows applications on a non-Windows computer. On this wiki page, we will show you how to install and use Wine for the Paradox Controller application. The instructions on this page come from this [WikiHow page](https://www.wikihow.com/Use-Wine-on-Linux).

### 1. Open the Terminal.
Open the Terminal application from your computer's Menu or Applications list.
You can also use 

### 2. Enable 32-bit architecture
If your computer uses a 64-bit processor, you'll need to enable 32-bit mode for your computer. 
Type this command in the Terminal to enable 32-bit mode:
``` 
sudo dpkg --add-architecture i386
```
Press **Enter** and then type your root password. After that, press again on **Enter**.

### 3. Point your computer's downloader to the Wine website.
Type this command to allow your computer to find the proper download files:
```
wget -nc https://dl.winehq.org/wine-builds/Release.key
```
Press **Enter** and after that input this command:
```
sudo apt-key add Release.key
```
This action will require the root password again.

### 4. Add the Wine repository to your library.
Depending on your Linux version, you'll enter one of the following strings:

* On **Ubuntu**: ```sudo apt-add-repository https://dl.winehq.org/wine-builds/ubuntu/```
* On **Mint**: ```sudo apt-add-repository 'deb https://dl.winehq.org/wine-builds/ubuntu/ xenial main'```

### 5. Update the downloaded packages.
Input this command line to update the downloaded packages:
```
sudo apt-get update
```
Then press **Enter**.
### 6. Select a download
Type this command to get the stable release of Wine:
```
sudo apt-get install --install-recommends winehq-stable
```
Then press **Enter**.
You will then need to type *y* in the Terminal and press **Enter** again. You will then need to type your root password. After that, Wine will start downloading. This might take a while.

## Installing Paradoxal Controller on Linux OS with Wine

### 1. Download the application.
[Download Paradoxal Controller](https://github.com/NextlightDev/ParadoxController/wiki/Download) with the installer or the portable version.

### 2. Open With Wine Windows Program Loader
Right click on the main application file (*\Paradoxal Controller.exe*) and 