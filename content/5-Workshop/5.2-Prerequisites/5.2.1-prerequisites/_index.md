---
title: "Prerequisites"
weight: 2
chapter: true
pre: " <b> 5.2. </b> "
---

# Prerequisites

## Requirements Before Starting

To complete this workshop successfully, please ensure you have prepared the necessary accounts and tools in advance.

## 1. AWS Account

### Creating an AWS Account (if you do not have one)

1. Go to [aws.amazon.com](https://aws.amazon.com)
2. Click **Create an AWS Account**
3. Enter your email, password, and account name
4. Complete email verification and credit card information

### Important Notes About Costs

> **⚠️ Important:** This workshop uses AWS services that may incur charges. However, AWS provides a **Free Tier** with:
> - **Lambda:** 1 million requests/month free
> - **S3:** 5GB storage free
> - **CloudFront:** 1TB transfer free
> - **API Gateway:** 1 million API calls/month free

## 2. AWS CLI v2

AWS CLI is the command-line tool for interacting with AWS services.

### Installation on Windows

1. Download the AWS CLI MSI installer: [AWS CLI MSI Download](https://awscli.amazonaws.com/AWSCLIV2.msi)
2. Run the `AWSCLIV2.msi` file and follow the instructions
3. Open Command Prompt and verify:

```bash
aws --version
# Output: aws-cli/2.x.x python...
```

### Installation on macOS/Linux

```bash
curl "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o "AWSCLIV2.pkg"
sudo installer -pkg AWSCLIV2.pkg -target /
```

### Configuring AWS Credentials

1. Log in to the AWS Console
2. Go to **IAM** → **Users** → **Create user**
3. Name the user: `lunagenz-admin`
4. Attach policies: `AdministratorAccess`
5. After creation, go to the **Security credentials** tab
6. Click **Create access key**
7. Configure locally:

```bash
aws configure
# AWS Access Key ID [None]: your-access-key
# AWS Secret Access Key [None]: your-secret-key
# Default region name [None]: ap-southeast-1
# Default output format [None]: json
```

## 3. Git

Git is used to clone source code and manage version control.

### Installation

```bash
# Windows (using Chocolatey)
choco install git

# macOS
brew install git

# Verify installation
git --version
```

## 4. VS Code

VS Code is the recommended code editor.

### Download and Install

1. Download from [code.visualstudio.com](https://code.visualstudio.com)
2. Install recommended extensions:
   - **AWS Toolkit** - Integration with AWS services
   - **Prettier** - Automatic code formatting
   - **Live Server** - Preview HTML/CSS

## 5. Source Code

Clone or download the LunaGenZ project source code:

```bash
# Clone from repository
git clone https://github.com/your-repo/lunagenz.git

# Or download directly from the instructor
```

### Project Directory Structure

```
lunagenz/
├── frontend/           # HTML, CSS, JavaScript files
│   ├── index.html
│   ├── styles.css
│   ├── app.js
│   └── assets/
├── backend/            # Lambda function code
│   ├── calculation/
│   │   ├── index.js
│   │   └── package.json
│   └── pdf-generator/
│       ├── index.js
│       └── package.json
└── scripts/           # Deployment scripts
```

## Environment Check

Run the check script to ensure everything is working:

```bash
# Check AWS credentials
aws sts get-caller-identity

# Check Git
git --version

# Check Node.js (if needed for local testing)
node --version
```

If everything works correctly, you will see information about your current AWS account.

---

## Next Steps

Move on to the **S3 Hosting** section to start deploying the Frontend.
