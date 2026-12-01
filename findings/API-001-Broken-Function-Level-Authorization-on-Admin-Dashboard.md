# Severity:
Critical

# Vulnerability Category:
Broken Function Level Authorization & Sensitive data exposure (CWE-200)

# Affected Functionality
Administrative Endpoints ```GET /api/admin/dashboard```

# Summary
The administrative API functionality lacks proper authentication and role-based access control (RBAC) enforcement. while testing authenticated API endpoints using a standard, low-privileged user account user account (alice), a request sent to ```GET /api/admin/dashboard``` succeeded with a 200 OK response instead of being rejected. Furthermore, the endpoint's response leaked an internal hard coded API secret in plaintext.

# Steps to Reproduce
1. Send a POST request to /api/login using standard administrative user credentials (alice / password) in the JSON request body.
2. Copy the JSON Web Token (JWT) returned in the authentication response.
3. In Burp Suite Repeater, craft a GET request to /api/admin/dashboard.
4. Send the request and observe that the server returns a 200 OK response containing administrative dashboard along with an exposed API secret.

# Expected Behavior
Administrative endpoints such as /api/admin/dashboard should require and enforce strict server-side-role based access control, rejecting any unauthenticated requests with 401 Unauthorized. And any non administrative user requests with 403 Forbidden. Sensitive API secrets should never be returned in API responses.

# Actual Behavior
The /api/admin/dashboard endpoint is exposed without authentication or role verification middleware, allowing a standard user to access administrative functionality and retrieve a hard coded API secret.

# Security Impact 
A low privileged user  unauthenticated attacker who discovers or enumerates the endpoint can bypass administrative access controls and harvest sensitive application secrets. Exposing  internal API keys can enable further lateral movement, unauthorized third party service access, or full compromise of the application environment.

# Recommended Remediation
1. Implement authentication middleware to verify a valid JWT on all ```/api/admin/*``` routes before processing requests.
2. Remove hard coded secrets from application responses and source code. storing sensitive keys securely in environment variables or a dedicated secrets manager.
