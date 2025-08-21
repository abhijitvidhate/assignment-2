# Prompt Logs

This document contains the technical prompts and responses specifically related to backend, frontend, alerting, and infrastructure setup used during the development of the `assignment-2` project.

---

## Prompts and Responses

### 1. **Testing Email Alerts**
- **Prompt**: "How to test email alerts for pipeline failures?"
- **Response**: Triggered the `EmailAlertTest` job in Jenkins, which sent a failure notification to Gmail using AWS SES.

### 2. **Verifying AWS SES Identities**
- **Prompt**: "How to verify Gmail IDs in AWS SES?"
- **Response**: Verified sender and recipient Gmail addresses in the AWS SES console by clicking the verification link sent to the inbox.

### 3. **Creating a High-Level Architecture Diagram**
- **Prompt**: "Create a high-level architecture diagram."
- **Response**: Provided a textual architecture summary, including components like Jenkins, AWS Lambda, DynamoDB, and React.js.

### 4. **Excluding `.terraform/` from Git**
- **Prompt**: "How to exclude `.terraform/` from Git?"
- **Response**: Added `.terraform/` to `.gitignore` to prevent Terraform files from being tracked.

### 5. **Removing Large Files from Git History**
- **Prompt**: "How to remove large files from Git history?"
- **Response**: Used `git filter-branch` to remove the `.terraform/` directory from the repository's history.

### 6. **Node.js Setup for Frontend**
- **Prompt**: "How to set up Node.js for a React.js frontend?"
- **Response**: Installed Node.js and used `npm` to install dependencies for the React.js frontend. Commands used:
  ```bash
  npm install
  npm start
  ```

### 7. **Deploying Frontend to AWS S3**
- **Prompt**: "How to deploy a React.js frontend to AWS S3?"
- **Response**: Built the React.js application using:
  ```bash
  npm run build
  ```
  Uploaded the build directory to an S3 bucket and configured the bucket for static website hosting.

### 8. **Setting Up the Backend**
- **Prompt**: "How to set up a Python backend for Jenkins monitoring?"
- **Response**: Created a Python-based backend to fetch Jenkins data and send email alerts. Used Flask for the API and integrated AWS SES for email notifications. Commands used:
  ```bash
  pip install flask boto3
  python app.py
  ```

### 9. **Debugging Email Alerts in the Backend**
- **Prompt**: "Why are email alerts not being sent for failed builds?"
- **Response**: Added logging to the `send_email_via_ses` function to capture errors. Verified AWS SES credentials and ensured the sender email was verified.

---

This document serves as a reference for the technical prompts and responses related to backend, frontend, alerting, and infrastructure setup during the project development.
