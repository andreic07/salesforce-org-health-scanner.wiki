# Product Vision

This page outlines the future direction of the Salesforce Org Health Scanner.

The current version provides CLI-based health checks, but the long-term vision is to evolve the project into a more complete health analysis and reporting platform for Salesforce orgs.

---

## Product Goal

Provide Salesforce developers and administrators with a lightweight but powerful tool for assessing:

- Security risk
- Limits consumption
- Automation complexity
- Org maintainability

---

## Current State

The tool currently supports:

- System Administrator analysis
- ORG LIMITS usage analysis
- Active Flows analysis

Results are displayed in the terminal in a structured CLI format.

---

## Target CLI Experience

Below is a mock of how the final CLI experience could look.

~~~text
==================================================
          Salesforce Org Health Report
==================================================

Org Name        : Salesforce Org Health & Security Scanner
Org Id          : 00DgL00000MVW77UAH
Username        : andreic.pdf.db86300be2ab@agentforce.com
Instance        : https://orgfarm-02394663c1-dev-ed.develop.my.salesforce.com

--------------------------------------------------
Overall Health Score: 82 / 100
Overall Status      : WARNING
--------------------------------------------------

[OK] SYSTEM ADMINISTRATOR CHECK
- Active System Administrators: 1
- Recommendation: The number of active System Administrator users is within the expected range.

[WARNING] ORG LIMITS
- DailyApiRequests                80%
- DailyAsyncApexExecutions        24%
- DataStorageMB                   61%
- FileStorageMB                   12%
- Recommendation: Monitor API usage closely to avoid hitting platform limits.

[OK] ACTIVE FLOWS
- Total Active Flows   : 2
- Total Inactive Flows : 0
- Process Types:
    - AutoLaunchedFlow : 1
    - Flow             : 1
- Recommendation: The number of active flows is within a reasonable range.

--------------------------------------------------
Top Recommendations
--------------------------------------------------
1. Monitor API request usage trends
2. Keep flow count under control as org complexity grows
3. Continue limiting privileged users
==================================================
~~~

---

## Future HTML Report

A future version of the project may generate a structured HTML report.

Potential sections:

- Executive summary
- Overall health score
- Security section
- Limits section
- Automation section
- Recommendations

---

## Future Dashboard Vision

A long-term evolution of the tool could include a dashboard-based UI with:

- Org health score visualization
- Historical trend analysis
- Multi-org comparison
- Configurable thresholds
- Exportable reports