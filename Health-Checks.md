# Health Checks

The core functionality of the tool is built around a set of health checks.

Each check analyzes a specific aspect of the Salesforce org and provides a risk evaluation.

---

## Overview

Health checks follow a consistent structure:

1. Data collection (API call)
2. Data analysis (evaluation logic)
3. Result formatting (output to CLI)

This design allows new checks to be added easily.

---

## Current Checks

### System Administrator Check

Analyzes active users with the System Administrator profile.

Evaluates risk based on:

- Number of active admin users

Output includes:

- List of admin users
- Risk level (OK / WARNING / HIGH RISK)
- Recommendation

---

### ORG LIMITS

Analyzes Salesforce org limits using the Limits API.

Evaluates:

- API usage
- Async Apex usage
- Storage usage

Calculates:

- Used vs remaining limits
- Usage percentage

Applies thresholds:

- < 70% → OK
- 70–90% → WARNING
- > 90% → CRITICAL

---

### Active Flows

Analyzes Salesforce Flows using the Tooling API.

Evaluates:

- Number of active flows
- Number of inactive flows
- Total versions per flow
- Last modified date
- Flow type (ProcessType)

Provides:

- Overview of automation complexity
- Detailed flow information

---

## Evaluation Model

Each check returns:

- A numeric value (count or percentage)
- A status (OK / WARNING / HIGH RISK / CRITICAL)
- A recommendation

This creates a consistent evaluation pattern across all checks.

---

## Output Format

Results are displayed in a structured CLI format:

- Section headers
- Grouped data
- Clear labels
- Human-readable values

---

## Design Principles

- Consistency across checks
- Clear separation between data and evaluation
- Easy extensibility
- Human-readable output

---

## Future Checks

Planned additions:

- Dangerous permissions detection
- Custom fields explosion detection
- Flow object mapping
- Org health scoring