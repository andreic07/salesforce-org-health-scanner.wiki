# Execution Flow

This page describes how the application executes from start to finish.

---

## Overview

The CLI tool follows a sequential execution flow:

1. User input
2. Authentication
3. Data retrieval
4. Data analysis
5. Output display

---

## Step-by-Step Flow

### 1. User Input

The user runs:

~~~bash
python main.py
~~~

The tool prompts for the Salesforce org alias.

---

### 2. Authentication

The tool retrieves authentication details using Salesforce CLI:

~~~bash
sf org display --target-org <alias> --json
~~~

The following values are extracted:

- accessToken
- instanceUrl
- username
- orgId

---

### 3. Data Retrieval

The tool calls Salesforce APIs:

- REST API → standard data (Organization, Users)
- Limits API → org limits
- Tooling API → flow metadata

---

### 4. Data Analysis

Each check processes data independently:

- System Administrator Check
- ORG LIMITS Check
- Active Flows Check

Each check:

- evaluates data
- applies thresholds
- generates status and recommendations

---

### 5. Output

Results are displayed in a structured CLI format.

Sections include:

- Organization info
- Security checks
- Limits usage
- Flow analysis

---

## Flow Summary

~~~text
User Input → Authentication → API Calls → Checks → Output
~~~
---

## Execution Flow - Figma Diagram

The diagram below illustrates how the application processes data from user input to final output.

![Execution Flow](https://github.com/user-attachments/assets/b00d6402-0f08-4375-a32a-7f95719cca69)

---

## Design Benefits

- Clear execution pipeline
- Easy debugging
- Modular processing
- Scalable for new checks