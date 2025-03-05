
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
