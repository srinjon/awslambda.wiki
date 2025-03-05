
## Node.js Installation
First, you need to check whether Node.js is installed on your local machine or not. If it is not installed, then follow these steps:

### How to install Node.js on Windows?
Node.js is a popular JavaScript runtime used for building backend applications like **AWS Lambda functions, APIs, and web servers**.

1. First, you need to download the Node.js installer. To do this, go to the official Node.js website at [https://nodejs.org/](https://nodejs.org/), where you will see two download options:
 - **LTS (Long-Term Support)** – ✅ Recommended for most users (more stable).
 - **Current** – Latest features, but may not be as stable.
then, click on the **LTS** version to download the installer(``.msi`` file) for Windows.

2. After opening the downloaded **.msi** file, click **“Next”**, accept the **License Agreement**, choose the installation path (the default is fine), and select **“Node.js runtime, npm package manager, and other tools”** (keep the default options). Then, click **“Install”** and wait for the installation process to complete. Finally, click **“Finish”** to complete the setup.

3. To check if **Node.js** and **npm (Node Package Manager)** are installed correctly, open your **Command Prompt** (press Win + R, type cmd, and hit Enter), then type:
```
node -v
```
This shows the **Node.js version** installed.

Then check: 
```
npm -v 
```
This shows the **npm version** installed.
### How to Install Node.js on Linux?
1. Before installing anything, it's best to update your package manager to make sure you're getting the latest versions. This ensures your system is ready for new installations. You need to run the following two commands:
``` 
sudo apt update
sudo apt upgrade -y
```
2. There are two common ways to install Node.js on Linux:
  - Install from **Ubuntu/Debian** Package Manager:
```
sudo apt install nodejs -y
sudo apt install npm -y
```
where **node.js: Installs Node.js** and **npm: Installs Node Package Manager**, which is used to manage Node.js packages.
  - Install Latest Version:
For the latest Node.js version, use **NodeSource**, for **Node.js 20.x** and install **Node.js**:
```
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
```
3. Now you need to check if Node.js and npm are installed properly or not by following these commands:
```
node -v
npm -v
```
This shows the **Node.js** version (e.g., v20.5.1) and the **npm** version (e.g., 9.8.1).
