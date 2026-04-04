# Authentication

The tool uses Salesforce CLI for authentication instead of implementing a custom OAuth flow.

---

## Overview

Authentication is handled by leveraging an already authenticated Salesforce CLI session.

This approach avoids the need for:

- Connected Apps
- OAuth flows
- Token management

---

## How It Works

1. The user logs into Salesforce using CLI:

~~~bash
sf org login web
~~~

2. The tool executes the following command:

~~~bash
sf org display --target-org <alias> --json
~~~

3. The CLI returns authentication details in JSON format.

4. The tool extracts:

- accessToken
- instanceUrl
- username
- orgId

---

## Implementation Details

Authentication logic is implemented in:

~~~text
sf_health_scanner/auth.py
~~~

The function:

~~~python
get_org_details(target_org)
~~~

uses Python's subprocess module to execute CLI commands and parse the response.

---

## Why This Approach

Using Salesforce CLI provides several advantages:

- No need to implement OAuth manually
- Secure token handling managed by CLI
- Faster development and setup
- Compatible with existing developer workflows

---

## Example Flow

1. User runs the scanner:

~~~bash
python main.py
~~~

2. The tool prompts for org alias.

3. The tool retrieves authentication details via CLI.

4. The tool uses the access token for API calls.

---

## Security Considerations

- Access tokens are not stored locally
- Tokens are retrieved dynamically at runtime
- Authentication relies on Salesforce CLI session management

---

## Notes

- The user must be authenticated via Salesforce CLI before running the tool
- The alias must match an existing authenticated org

---

## Future Improvements

- Support for direct OAuth authentication
- Multi-org configuration
- Token caching strategies