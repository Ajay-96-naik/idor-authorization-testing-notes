# IDOR & Authorization Testing Notes

## Overview
This repository demonstrates my practical approach to identifying IDOR (Insecure Direct Object Reference) vulnerabilities in web applications.

## Approach
- Intercept requests using Burp Suite
- Identify endpoints with object identifiers (user_id, order_id)
- Modify parameters to test unauthorized access
- Analyze server responses for missing authorization checks

## Example
Request:
GET /api/user?id=123

If changing the ID to another user (e.g., 124) returns their data, it indicates an IDOR vulnerability.

## Tools Used
- Burp Suite
- Browser DevTools

## Impact
- Unauthorized data access
- Data leakage
- Possible data modification

## Remediation
- Implement proper server-side authorization
- Validate user ownership before returning data

## Future Improvements
- Automate IDOR detection using Python
- Extend testing to API authorization flows

## Note
This repository is based on my hands-on experience in bug bounty and real-world testing.
