# Technical Design Document

## High-Level Architecture

### Overview
The project consists of the following components:

1. **Infrastructure**:
   - Managed using Terraform.
   - AWS resources include EC2, S3, Lambda, and DynamoDB.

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

## API Structure

### Base URL
`https://3.94.103.22:8080/`

### Routes

1. **GET /pipelines**
   - **Description**: Fetches a list of pipelines and their statuses.
   - **Sample Response**:
     ```json
     [
       {
         "id": "pipeline-1",
         "status": "success",
         "lastRun": "2025-08-20T12:00:00Z"
       },
       {
         "id": "pipeline-2",
         "status": "failed",
         "lastRun": "2025-08-20T14:00:00Z"
       }
     ]
     ```

2. **POST /alerts**
   - **Description**: Sends an email alert for a failed pipeline.
   - **Request Body**:
     ```json
     {
       "pipelineId": "pipeline-2",
       "email": "abs.vidhate11@gmail.com"
     }
     ```
   - **Sample Response**:
     ```json
     {
       "message": "Alert sent successfully."
     }
     ```

3. **GET /metrics**
   - **Description**: Fetches metrics for a specific pipeline.
   - **Query Parameters**:
     - `pipelineId`: The ID of the pipeline.
   - **Sample Response**:
     ```json
     {
       "pipelineId": "pipeline-1",
       "metrics": {
         "successRate": 95,
         "averageDuration": "5m30s"
       }
     }
     ```

4. **GET /jobs**
   - **Description**: Fetches details of Jenkins jobs, including their last build status.
   - **Sample Response**:
     ```json
     {
       "_class": "hudson.model.Hudson",
       "jobs": [
         {
           "_class": "hudson.model.FreeStyleProject",
           "name": "EmailAlertTest",
           "lastBuild": {
             "_class": "hudson.model.FreeStyleBuild",
             "duration": 236,
             "number": 7,
             "result": "FAILURE",
             "timestamp": 1755701713227
           }
         }
       ]
     }
     ```

---

## Database Schema

### DynamoDB Tables

1. **Pipelines**
   - **Primary Key**: `pipelineId` (String)
   - **Attributes**:
     - `status` (String): Status of the pipeline (e.g., success, failed).
     - `lastRun` (String): Timestamp of the last run.

2. **Metrics**
   - **Primary Key**: `pipelineId` (String)
   - **Attributes**:
     - `successRate` (Number): Percentage of successful runs.
     - `averageDuration` (String): Average duration of pipeline runs.

---

## UI Layout

### Overview
The frontend is a React.js application designed to visualize pipeline metrics and statuses. It consists of the following pages:

1. **Dashboard**:
   - Displays a list of pipelines with their statuses.
   - Includes a search bar to filter pipelines.

2. **Pipeline Details**:
   - Shows detailed metrics for a selected pipeline.
   - Includes a graph of success rates over time.

3. **Alerts**:
   - Allows users to configure email alerts for specific pipelines.

### Explanation
- **Dashboard**:
  - Each pipeline is represented as a card with its name, status, and last run time.
  - Status is color-coded (e.g., green for success, red for failure).

- **Pipeline Details**:
  - Metrics are displayed in a tabular format.
  - A line chart visualizes the success rate over time.

- **Alerts**:
  - A form allows users to input their email and select a pipeline for alerts.
  - Submissions trigger the backend API to configure alerts.

---
Textual Architecture Diagram -

+-------------------+         +-------------------+         +-------------------+
|                   |         |                   |         |                   |
|   Jenkins Server  | <------ |   AWS EC2         | ------> |   Jenkins API     |
|   (Docker)        |         |   Instance        |         |   (Port 8080)     |
|                   |         |                   |         |                   |
+-------------------+         +-------------------+         +-------------------+
         |                                 |
         |                                 v
         |                        +-------------------+
         |                        |                   |
         |                        | AWS CloudWatch    |
         |                        | (Event Rule)      |
         |                        | Triggers Lambda   |
         |                        +-------------------+
         |                                 |
         v                                 v
+-------------------+         +-------------------+         +-------------------+
|                   |         |                   |         |                   |
| AWS Lambda        | ------> | AWS DynamoDB      | <------ |   Frontend        |
| (Jenkins Monitor) |         | (Pipeline Data)   |         |   Dashboard       |
|                   |         |                   |         |   (React.js)      |
+-------------------+         +-------------------+         +-------------------+
         |
         v
+-------------------+
|                   |
|   AWS SES         |
| (Email Alerts)    |
+-------------------+

This document provides a comprehensive overview of the project's technical design, ensuring clarity and alignment across all components.
