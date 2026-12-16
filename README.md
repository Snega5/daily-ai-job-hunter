# Daily AI Job Hunter

An AI-powered job discovery and recommendation automation system built using n8n, Gemini AI, Apify and JavaScript.

## Overview

Daily AI Job Hunter automates the process of discovering relevant job opportunities, evaluating candidate suitability, verifying application links and delivering personalized job recommendations through email.

## Features

- Automated daily execution at 11 AM
- Recent job discovery using Apify
- AI-powered job suitability analysis
- Resume-based skill matching
- Fresher eligibility filtering
- Job match scoring
- Structured AI-generated output
- Application link verification
- Google Sheets integration
- Automated email notifications
- Location and experience-based filtering

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow orchestration |
| Gemini AI | Intelligent job analysis |
| Apify | Job data collection |
| JavaScript | Data processing and filtering |
| Google Sheets | Job result storage |
| Gmail | Automated email delivery |
| Google Cloud OAuth | Authentication |

## Workflow Architecture

Schedule Trigger → Job Collection → Data Processing → AI Analysis → Link Verification → Final Filtering → Google Sheets → Gmail

The workflow consists of 45 interconnected nodes supporting automated job discovery, analysis, validation and delivery.

## Getting Started

1. Install n8n.
2. Clone this repository.
3. Import workflow.json into n8n.
4. Configure your Apify and Gemini API credentials.
5. Configure Google Sheets and Gmail credentials.
6. Replace placeholder values with your own configuration.
7. Test the workflow before activating the schedule.

## Security

Sensitive credentials, API tokens, personal email addresses and private spreadsheet identifiers have been removed from the published workflow.

Users must configure their own credentials before execution.

## Project Status

Functional personal automation with successful email delivery and Google Sheets integration.

## Author

Snega R

- Portfolio: https://snega-rajalingam-portfolio.netlify.app
- GitHub: https://github.com/Snega5

## Project Screenshots

### 1. n8n Automation Workflow
![Workflow](screenshots/workflow.png)

### 2. Automated Daily Email Report
![Email Report](screenshots/email-report.png)

### 3. Google Sheets Job History
![Job History](screenshots/job-history.png)
