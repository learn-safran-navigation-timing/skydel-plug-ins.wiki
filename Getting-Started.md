# Development Environment

## Ubuntu 18.04

### System Update

```
sudo apt update
sudo apt dist-upgrade  
```

### Compiler gcc 7.3
The gcc compiler is already installed on Ubuntu, you don’t need to install anything. Make sure you have the right version.

```
gcc -v 
```

### Qt Open Source 5.12.3

1. Download latest online installer: https://www.qt.io/download-open-source.  
2. Install Qt version **5.12.3** to _/opt/Qt_.
    > **IMPORTANT** : Only select the **Desktop gcc 64-bit** and **Qt Creator** (latest version).
3. To make sure you are using the right kit open Qt Creator.
    - Go to _Tools -> Options -> Build & Run_. 
    - Go to Kits tab, Select **Desktop Qt 5.12.3 GCC 64bit**.
    - The compiler should be **GCC (C++, X86 64bit in /usr/bin)**.
    - The Qt version should be **Qt 5.12.3 GCC 64bit**.

### Git

```
sudo apt install git  
```

## Windows 10

### Microsoft Visual Studio 2017 Community for Windows Desktop

For a new installation :
1. Download latest online installer: https://visualstudio.microsoft.com/vs/older-downloads/.
2. Open the installer.
3. In Workloads, select **Desktop development with C++**.

To update an installation :
1. Go to Control _Panel->Programs->Programs and Features_. 
2. Right-click on **Microsoft Visual Studio Installer**, and select **Change**. 
3. If your version is not 15.9.25 or over, you should find and click on the **Update** button.

### Qt Open Source 5.12.3

1. Download latest online installer: https://www.qt.io/download-open-source.  
2. Install Qt version **5.12.3**.
    > **IMPORTANT** : Only select the **MSVC 2017 64-bit** and **Qt Creator** (latest version).
3. To make sure you are using the right kit open Qt Creator.
    - Go to _Tools -> Options -> Build & Run_. 
    - Go to Kits tab, Select **Desktop Qt 5.12.3 MSVC2017 64bit**.
    - The compiler should be **Microsoft Visual C++ Compiler 15.9 (amd64)**.
    - The Qt version should be **Qt 5.12.3 MSVC2017 64bit**.

### Git

Download latest installer : https://gitforwindows.org/.

# Cloning the Repository

To get the repository for the first time :

```
git clone https://github.com/learn-orolia/skydel-plug-ins
```

To update the repository :

```
git pull
```

To get a specific version :

```
git checkout VERSION
```

# Plug-In Compilation

1. Open _skydel_plugin.pro_ project file with Qt Creator.
2. In the **Configure Project** select corresponding kit and click **Configure Project**.
3. In **Projects**, make sure **Shadow build** is disable.
4. To build right click on the root folder and select **Rebuild**.
5. Build result can be found in the root folder under _bin_.

# Using a Plug-In in Skydel

1. Move the compiled plugin to _Plug-ins_ folder located in Skydel Data Folder.
    > **NOTE** : Compiled plug-in is a shared library( _.dll_ or _.so_),
2. Launch Skydel and add plug-ins via _Settings / Plug-ins / Add Plug-in..._.
