# Overview
This repository documents a manual gray-box security assessment of an intentionally vulnerable Node.js/Express REST API(vulnerable-node-api).
Testing was conducted using Burp Suite Proxy and repeater alongside source code review to identify vulnerabilities mapped to the OWASP API Security Top 10.

# Assessment Details
* Target: Node.js/Express Rest API (Locally Hosted)
* Methodology: Manual Gray-Box API Security Testing
* Tools Used: Burp Suite(proxy, Repeater), Firefox
* Status: Ongoing

# Key Objectives
* Map Rest API endpoints, HTTP methods and jwt authentication flows.
* Evaluate object-level (BOLA/IDOR), property level and function level authorization flaws
* Test input validation against SQL injection, Command injection and path travesal.
* Provide reproducible HTTP requests, impact analysis.

  
