# Assignment-2

## Setup & Run Instructions

### Prerequisites
- Ensure you have the following installed:
  - `git`
  - `terraform`
  - `docker`
  - `aws-cli`
  - `xz` (for compression)

### Steps to Setup
1. **Clone the Repository**:
   ```bash
   git clone https://github.com/abhijitvidhate/assignment-2.git
   cd assignment-2
   ```

2. **Initialize Terraform**:
   Navigate to the `infra` directory and initialize Terraform:
   ```bash
   cd infra
   terraform init
   ```

3. **Apply Terraform Configuration**:
   Deploy the infrastructure:
   ```bash
   terraform apply
   ```

4. **Run Backend Services**:
   Navigate to the `backend` directory and start the services:
   ```bash
   cd ../backend
   docker-compose up -d
   ```

5. **Access the Application**:
   - Frontend: Navigate to the `frontend` directory and deploy or serve the application.
   - Backend: Ensure the backend APIs are running and accessible.

### Cleanup
To destroy the infrastructure:
```bash
cd infra
terraform destroy
```

---

## Architecture Summary

### High-Level Components
1. **Infrastructure**:
   - Managed using Terraform.
   - AWS resources include EC2, S3, and Lambda.

2. **Backend**:
   - Python-based API for processing and monitoring.
   - Dockerized for easy deployment.

3. **Frontend**:
   - React.js application for visualization.
   - Hosted on AWS S3.

4. **Monitoring**:
   - Jenkins for CI/CD pipeline monitoring.
   - AWS CloudWatch for scheduled tasks.

### Data Flow
1. Jenkins triggers pipeline executions.
2. AWS Lambda fetches pipeline data and stores it in DynamoDB.
3. Backend APIs expose the data to the frontend.
4. Frontend visualizes metrics and statuses.

---

## How AI Tools Were Used

### Prompts and Examples
1. **Debugging Terraform Issues**:
   - Prompt: "How to exclude `.terraform/` from Git?"
   - Response: Added `.terraform/` to `.gitignore`.

2. **Optimizing File Size**:
   - Prompt: "How to compress a directory under 100 MB?"
   - Response: Used `xz` for high compression.

3. **Architecture Design**:
   - Prompt: "Create a high-level architecture diagram."
   - Response: Provided a textual architecture summary.

4. **Git Troubleshooting**:
   - Prompt: "Permission denied to GitHub repo."
   - Response: Resolved SSH key issues and updated Git configuration.

---

## Key Learning and Assumptions

### Key Learnings
- **Terraform Best Practices**:
  - Exclude `.terraform/` from version control.
  - Use `terraform init` to regenerate provider binaries.
- **Compression Techniques**:
  - `xz` provides better compression for large files.
- **Git Management**:
  - Use `.gitignore` to prevent unnecessary files from being tracked.
  - Resolve SSH key conflicts for seamless Git operations.

### Assumptions
- The user has basic knowledge of Terraform, Docker, and AWS.
- AWS credentials are configured locally using `aws configure`.
- The `.terraform/` directory can be regenerated as needed.
- The frontend and backend services are compatible with the deployed infrastructure.

---

## Email Alert Test

We triggered the `EmailAlertTest` job to verify the email alerting functionality. The job was configured to simulate a pipeline failure and send an email notification to a Gmail account.

#### Steps:
1. **Trigger the Job**:
   - Navigate to the Jenkins dashboard.
   - Select the `EmailAlertTest` job.
   - Click on **Build Now** to trigger the job.

2. **Simulate a Pipeline Failure**:
   - The job was designed to fail intentionally by introducing a deliberate error in the pipeline.

3. **Email Notification**:
   - Upon failure, the backend invoked the `send_email_via_ses` function.
   - An email was sent to the configured Gmail address with the subject "Pipeline Failure Alert" and details about the failure.

4. **Verify the Email**:
   - Check the Gmail inbox for the alert.
   - Confirm that the email contains the expected subject and body.

This test validated the end-to-end email alerting functionality for pipeline failures.

---

### AWS SES Verified Identities

To enable email notifications, we used AWS Simple Email Service (SES) to send emails. AWS SES requires email addresses to be verified before they can be used as senders or recipients.

#### Steps to Verify Gmail IDs:
1. **Access AWS SES Console**:
   - Navigate to the AWS SES Management Console.
   - Select the **Verified Identities** section.

2. **Add Email Addresses**:
   - Add the Gmail addresses to be used as the sender and recipient.
   - For example:
     - Sender: `abs.vidhate11@gmail.com`
     - Recipient: `abhijit.vidhate11@gmail.com`

3. **Verify the Email Addresses**:
   - AWS SES sends a verification email to the added Gmail addresses.
   - Open the Gmail inbox and click the verification link in the email.

4. **Check Verification Status**:
   - Once verified, the email addresses appear as "Verified" in the AWS SES console.

#### Usage in the Project:
- The sender email (`abs.vidhate11@gmail.com`) was used in the `send_email_via_ses` function.
- The recipient email (`abhijit.vidhate11@gmail.com`) was used to receive pipeline failure alerts.

This setup ensured that email alerts were successfully sent and received during the `EmailAlertTest` job.
