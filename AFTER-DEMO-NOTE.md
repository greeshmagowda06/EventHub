# After version – remediation

The POST `/api/events` handler validates the request and builds a new object from explicitly approved fields, including the authenticated user's ID. The same custom Semgrep rule should not match this route. A zero result for this one rule does not prove the application is free of all vulnerabilities.
