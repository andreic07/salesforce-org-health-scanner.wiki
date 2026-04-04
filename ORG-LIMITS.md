# ORG LIMITS

This check analyzes Salesforce org limits using the Limits REST API and evaluates current usage against predefined thresholds.

---

## Data Source

The data is retrieved from the Salesforce Limits API:

~~~text
/services/data/vXX.X/limits
~~~

This endpoint provides real-time information about various system limits.

---

## Tracked Limits

The tool focuses on key limits that impact system performance and scalability:

- Daily API Requests
- Daily Async Apex Executions
- Daily Bulk API Requests
- Data Storage (MB)
- File Storage (MB)

---

## Data Processing

For each limit, the tool extracts:

- Maximum allowed value
- Remaining value

Then calculates:

- Used = Max - Remaining
- Usage Percentage = (Used / Max) * 100

---

## Threshold Evaluation

Each limit is evaluated using predefined thresholds:

- Below 70% → OK
- Between 70% and 90% → WARNING
- Above 90% → CRITICAL

---

## Output Example

~~~text
DailyApiRequests
Used: 12000 / 15000 (80%)
Remaining: 3000
Status: WARNING
~~~

---

## Implementation

The logic is implemented in:

~~~text
sf_health_scanner/checks/limits_check.py
~~~

Main functions:

- check_org_limits() → retrieves and processes raw limit data
- evaluate_org_limits() → applies thresholds and generates status

---

## Purpose

This check helps identify potential risks before hitting Salesforce limits.

It enables proactive monitoring of:

- API consumption
- Automation usage
- Storage growth

---

## Design Considerations

- Focuses only on relevant limits (avoids noise)
- Uses percentage-based evaluation for consistency
- Provides human-readable output
- Easily extensible for additional limits

---

## Limitations

- Not all Salesforce limits are included
- Thresholds are static (not configurable yet)
- No historical tracking (real-time only)

---

## Future Improvements

- Configurable thresholds
- Historical tracking and trends
- Alerts for critical limits
- Integration with scoring system