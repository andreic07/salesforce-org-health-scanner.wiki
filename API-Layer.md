# API Layer

The API layer is responsible for all communication between the tool and Salesforce.

It provides reusable functions for interacting with different Salesforce APIs.

---

## Overview

The tool communicates with Salesforce using:

- REST API → for standard data queries
- Limits API → for org limits usage
- Tooling API → for metadata and technical components

All API logic is centralized in a single module:

~~~text
sf_health_scanner/api.py
~~~

---

## Authentication

All API requests use the access token retrieved via Salesforce CLI.

Each request includes the following HTTP header:

~~~text
Authorization: Bearer <access_token>
~~~

This ensures that requests are authenticated against the target org.

---

## REST API (SOQL Queries)

Used for retrieving standard Salesforce data.

Example endpoint:

~~~text
/services/data/vXX.X/query?q=<SOQL>
~~~

Used in the project for:

- Organization data
- User queries (System Administrator check)

---

## Limits API

Used to retrieve current org limits.

Endpoint:

~~~text
/services/data/vXX.X/limits
~~~

Returns:

- Max limits
- Remaining limits

The tool calculates:

- Used values
- Usage percentage
- Threshold-based status

---

## Tooling API

Used for accessing technical and metadata-related data.

Example endpoint:

~~~text
/services/data/vXX.X/tooling/query?q=<SOQL>
~~~

Used in the project for:

- Flow analysis
- Version tracking
- Automation insights

---

## Implementation

The API layer provides the following functions:

### run_soql_query()

Executes standard SOQL queries via REST API.

---

### get_org_limits()

Retrieves org limits from the Limits API.

---

### run_tooling_query()

Executes queries against the Tooling API.

---

## Error Handling

Each API request:

- Validates HTTP status code
- Raises exceptions on failure
- Returns parsed JSON responses

---

## Design Benefits

- Centralized API logic
- Reusable functions across checks
- Easy to extend for new endpoints
- Clean separation from business logic

---

## Future Improvements

- Retry mechanisms for failed requests
- Rate limit handling
- Async request support
- Logging and monitoring