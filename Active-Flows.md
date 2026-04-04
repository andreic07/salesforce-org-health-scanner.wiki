# Active Flows

This check analyzes Salesforce Flows using the Tooling API to evaluate automation complexity and flow lifecycle.

---

## Data Source

The data is retrieved using the Salesforce Tooling API:

~~~text
/services/data/vXX.X/tooling/query?q=<SOQL>
~~~

The query is executed against the Flow object.

---

## Retrieved Data

The tool retrieves the following fields:

- DeveloperName (API Name)
- VersionNumber
- Status (Active / Inactive)
- ProcessType
- LastModifiedDate

---

## Core Logic

### Grouping

Flows are grouped by DeveloperName.

This allows the tool to:

- Identify all versions of the same flow
- Determine the active version
- Count total versions

---

### Version Analysis

For each flow:

- All versions are collected
- Versions are sorted in descending order
- The active version is identified
- Total number of versions is calculated

---

### Active vs Inactive

The tool distinguishes between:

- Active flows → currently running in the org
- Inactive flows → no active version

This provides a clear overview of automation usage.

---

### Process Type Distribution

Flows are grouped by ProcessType:

Examples:

- Flow
- AutoLaunchedFlow

This helps identify the type of automation used in the org.

---

## Output

The check provides:

- Total number of active flows
- Total number of inactive flows
- Distribution by process type
- Detailed information for each active flow

---

## Output Example

~~~text
Display_Message_Flow
  Active Version : 1
  Total Versions : 1
  Last Modified  : 19.03.2026 19:58
  Process Type   : Flow
~~~

---

## Implementation

The logic is implemented in:

~~~text
sf_health_scanner/checks/flows_check.py
~~~

Main functions:

- check_flows() → retrieves flow data from Tooling API
- analyze_flows() → processes and groups flow data
- evaluate_active_flows() → evaluates automation complexity

---

## Evaluation

Automation complexity is evaluated based on the number of active flows:

- Low number → OK
- Medium number → WARNING
- High number → HIGH RISK

---

## Purpose

This check helps identify:

- Over-engineered automation
- Excessive number of flows
- Potential maintenance complexity
- Flow lifecycle issues (many versions)

---

## Design Considerations

- Uses DeveloperName for consistent identification
- Groups flows to correctly handle versioning
- Formats dates for better readability
- Focuses on active flows for relevance

---

## Limitations

- Does not directly map flows to Salesforce objects
- Limited visibility into flow logic (only metadata)
- No performance analysis

---

## Future Improvements

- Flow-to-object mapping
- Detection of duplicate flows
- Naming convention validation
- Complexity scoring based on number of versions