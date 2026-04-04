# Architecture

The project follows a modular architecture that separates responsibilities across different layers.

---

## Structure

~~~text
sf_health_scanner/
    auth.py
    api.py
    checks/
        system_admin_check.py
        limits_check.py
        flows_check.py

main.py
~~~

---

## Components

### auth.py
Handles authentication using Salesforce CLI.

This module retrieves access tokens and connection details by executing Salesforce CLI commands and parsing the JSON response.

---

### api.py
Responsible for all communication with Salesforce APIs.

It provides reusable functions for:

- Executing SOQL queries via REST API
- Retrieving org limits via Limits API
- Querying metadata via Tooling API

---

### checks/
Contains independent health check modules.

Each check follows a consistent pattern:

- Data collection (API call)
- Evaluation (business logic)
- Result formatting

Current checks:

- system_admin_check.py → analyzes active System Administrator users
- limits_check.py → evaluates org limits usage
- flows_check.py → analyzes flow complexity and lifecycle

---

### main.py
Entry point of the CLI tool.

Responsibilities:

- Reads user input (org alias)
- Retrieves authentication details
- Executes all health checks
- Displays results in a structured format

---

## Data Flow

The application follows a clear execution flow:

1. User runs the CLI tool
2. Salesforce CLI provides authentication details
3. API layer retrieves data from Salesforce
4. Check modules analyze the data
5. Results are displayed in the terminal

---

## Design Principles

- Separation of concerns  
  Each module has a single responsibility

- Modularity  
  New checks can be added without modifying existing code

- Reusability  
  API layer functions are reused across all checks

- Extensibility  
  The architecture supports future features like scoring and reporting

- Readability  
  Clear structure and naming improve maintainability