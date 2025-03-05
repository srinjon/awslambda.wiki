# Prerequisite
You need to follow such steps before creating your first **AWS Lambda** function:
1. [Sign in to your AWS Account](#sign-in-to-your-aws-account)
2. [Create an IAM Role for AWS Lambda](#create-an-iam-role-for-aws-lambda)
3. [Install and Configure AWS CLI](#install-and-configure-aws-cli)
4. [Install a Code Editor](#install-a-code-editor)
5. [Install AWS SDK for Your Programming Language](#install-aws-sdk-for-your-programming-language)
## Sign in to your AWS Account
1. To sign in to your AWS account, first visit [https://aws.amazon.com/](https://aws.amazon.com/), click on **"My Account"**, and then select **"AWS Management Console"**. If you already have an AWS account, click on **"Sign in using root user email"**; otherwise, click on **"Create a new AWS Account"** from the **"IAM user sign-in"** section.
###### AWS Management Console
![image](https://github.com/user-attachments/assets/989046ff-b94a-46aa-a7db-57f29d04cc00)

2. If you already have an AWS account, click on **"Sign in using root user email"**. On the sign-in page, select **"Root user"** to get unrestricted access. Then, enter your **"root user email address"** and click **"Next"**. After that, enter your **"password"** and click the **"Sign in"** button. 
<img width="1440" alt="Screenshot 2025-03-04 at 11 26 54 PM" src="https://github.com/user-attachments/assets/66dbd134-e8a6-47a1-b7e1-8c351c12170a" />

3. After logging in, you may be prompted to register **"multi-factor authentication (MFA)"**. If you don't want to set up MFA at this time, click **"Skip for now"**. Once this is done, your sign-in process is complete, and you're all set to start building with **"AWS Lambda"**.

4. If you don't have an AWS account, click on **"Create a new AWS Account"** from the **"IAM user sign-in"** section. You will be redirected to the **"Sign up for AWS"** page, where you need to enter a new **"root user email address"** and an **"AWS account name"**, then click on **"Verify email address"**. After completing the security verification, you will be prompted to create a **"password"** for your AWS account and provide the required additional details.

5. Now, in the **"Create your password"** section, enter your new **root user password**, confirm the password in the **"Confirm root user password"** field, and click **"Continue"** to proceed. Next, in the **"Contact Information"** section, provide your personal details, including **full name**, **country**, **address**, **city**, **state**, and **postal code**. After filling in the required information, click **"Agree and Continue"**.

6. Now, you will see the **"Billing Information"** section, where you need to select a plan to use your AWS account. To use **AWS Lambda**, you can choose the **12-month free tier plan**, which is usually sufficient for getting started. You will need to provide your **credit/debit card details** and enter your **PAN number** (if you have a PAN card). After filling in the required information, click on **"Verify and Continue"** to proceed to the next step.

7. After selecting the free tier plan, you will need to confirm your identity. In the **"Confirm your identity"** section, select the **"Primary purpose of account registration"**(whether it's for personal use, a company, or business development purposes) and choose the **"Ownership type"**. Once you have provided this information, click **"Continue"** to proceed to the final step.

8. After verifying your identity, your AWS account will be ready. You can now log in to your AWS account through the [AWS Management Console](https://aws.amazon.com/console/) by following the steps mentioned above in **1, 2, and 3**.


## Create an IAM role for AWS Lambda
Now, you need to create an **IAM (Identity and Access Management)** role for AWS Lambda because Lambda functions need permissions to interact with other AWS services and resources securely.

1. After logging into your AWS account, you need to create an **IAM role**. First, open the [Identity and Access Management (IAM) Console](https://console.aws.amazon.com/iam/). In the **IAM Dashboard**, click on **"Roles"** under the **"Access Management"** section in the left-hand menu.

2. Now, on the **"Roles"** dashboard, click on **"Create Role"**. In the **"Select Trusted Entity"** section, choose **"AWS Service"** as the trusted entity type and select **"Lambda"** as the use case. Click **"Next"**. In the **"Add Permissions"** section, search for **"AWSLambdaBasicExecutionRole"**, select this policy, and click **"Next"**. Then, provide a **role name** (for example, **LambdaExecutionRole**) and click **"Create Role"**. Once created, you will see your role name **"LambdaExecutionRole"** listed on the dashboard.
###### IAM role dashboard
![IAM role dashboard](https://github.com/srinjon/awslambda/blob/main/Screenshot%20from%202025-03-04%2016-34-01.png)

3. Now, if you click on the specific role **"LambdaExecutionRole"**, you will see the **summary** of this role. From there, copy the **ARN (Amazon Resource Name)** and make a note of it, as it is required when deploying your **Lambda function** through the **AWS CLI (Command Line Interface)**.
The IAM role ARN looks like this: 
```
arn:aws:iam::891377147817:role/LambdaExecutionRole
```

## Install and Configure AWS CLI
Now, you need to install the AWS CLI (Command Line Interface) tool. This tool allows you to manage and interact with your AWS services directly from your command line or terminal instead of always using the AWS Management Console (web interface).
### How to Install AWS CLI on Windows?
1. To download and install AWS CLI on Windows, you have to go to the official **AWS CLI Download** Page:  
https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html

2. After you enter the official **AWS CLI download page**, scroll down and download the Windows version **(.msi file)**. After the download finishes, find the **".msi file"** in your folder. Double-click it to open the **installation wizard.** Then, follow the steps on the screen and complete the setup. You can use the **default settings** unless you want to change the **installation path.**

3. Once the installation is complete, you need to verify whether the CLI is installed or not. To do this, open the **Command Prompt (CMD)** or **Windows PowerShell**, type the following command, and press **Enter**.
```
aws  --version
```
4. You should see the installed AWS CLI version displayed (for example: aws-cli/2.x.x).
Now your AWS CLI is installed and ready to use on **windows**.
### How to Install AWS CLI on Linux?
1. First, you need to update your system packages:
```
sudo apt update
```
2. Install the unzip package if it's not installed on your local machine:
```
sudo apt install unzip
```
3. Now, to download the **AWS CLI installation file**, **copy** this below command and **paste** it on your command terminal:
```
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
```
4. After successful installation of this file, you need to unzip this installation file:
```
unzip awscliv2.zip
```
5. Now run this below command of the installer at your final step:
```
sudo ./aws/install
```
6. Finally, AWS CLI installation is done on your Linux machine. Now you need to verify that AWS CLI is installed correctly or not through this command:
```
aws --version
```
7. If the installation was successful, you'll see something like:
```
aws-cli/2.x.x Python/3.x.x Linux/...

```
Now, your AWS CLI is installed and ready to use on **linux**.
### How to Install AWS CLI on macOS?
1. First, visit the official **AWS CLI** download page, navigate to the **macOS** section, and download the **".pkg" installer file** to your specific folder.
2. Now, go to the folder where you downloaded the **“.pkg”** file. Double-click on the file to launch the installer, and follow the on-screen instructions to complete the installation.
#### But if you prefer to install AWS CLI through Homebrew, follow these steps:
1. First, if you don't have any Homebrew, then open your terminal and run this command
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
2. Then, update this homebrew before starting the installation of AWS CLI:
```
brew update
```
3. Then, you need to run the following command to install **AWS CLI v2**:
```
brew install awscli
```
4. After installation is complete, check the version to confirm it’s installed:
```
aws --version
```
5. You should see output like:
```
aws-cli/2.x.x Python/3.x.x macOS/xx.xx source/x86_64
```
Now, your AWS CLI is installed and ready to use on **macOS via Homebrew**.

6. If you want to upgrade the AWS CLI to the latest version in the future, then just run:
```
brew upgrade awscli
```
## Install a Code Editor
To make your code easier to debug and manage, you now need to install a text editor where you will write your first Lambda function.
##### Recommended IDEs for AWS Lambda Development:

 - Visual Studio Code (Best for JavaScript/Node.js)
 - PyCharm (Best for Python)
 - ntelliJ IDEA (Best for Java/Scala)

## Install AWS SDK for Your Programming Language
The **AWS SDK (Software Development Kit)** is required when your application or AWS Lambda function needs to interact with **AWS services** programmatically. It provides **pre-built functions** and **APIs** that make it easier to communicate with AWS services like **S3, DynamoDB, SNS, SQS, Lambda, and more.**

Now, you can install the AWS SDK using the following command based on the programming language you use: 

### 1. JavaScript/Node.js
AWS SDK v3 (modular): 
```
npm install @aws-sdk/client-s3
```
or install the full SDK v2:
```
npm install aws-sdk
```
### 2. Python
```
pip install boto3
```
### 3. Java
```
<dependency>
  <groupId>software.amazon.awssdk</groupId>
  <artifactId>s3</artifactId>
  <version>2.25.13</version>
</dependency>
```
Or with **Gradle**:
```
implementation 'software.amazon.awssdk:s3:2.25.13'
``` 
### 4. PHP
```
composer require aws/aws-sdk-php
```
### 5. Go
```
go get github.com/aws/aws-sdk-go-v2
```
### 6. Ruby
```
gem install aws-sdk
```
### 7. .NET (C#)
```
dotnet add package AWSSDK.S3
```
### 8. C++

Use [AWS SDK for C++ installer guide](https://github.com/aws/aws-sdk-cpp) and CMake to integrate.

**When is AWS SDK required?**

AWS SDK is required when you interact with AWS services inside Lambda, such as:

- **S3:** Upload/download files
- **DynamoDB:** Store/retrieve data
- **SQS:** Send/receive messages
- **SNS:** Send notifications
- **SES:** Send Emails
> ***Note: But if your Lambda function only processes data internally (like arithmetic operations), you don’t need AWS SDK.***
