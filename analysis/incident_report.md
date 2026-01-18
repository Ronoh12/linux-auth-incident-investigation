# 🚨 Security Incident Report: SSH Brute-Force Attempt

## Summary
Multiple failed SSH login attempts were detected against the Linux authentication service, indicating a brute-force attack targeting privileged accounts.

## Detection
The incident was identified through analysis of authentication logs showing repeated failed login attempts from external IP addresses.

## Impact
No successful unauthorized access was detected. One legitimate login was observed from an internal IP address.

## Severity
**Medium** — brute-force attempts observed, but no compromise confirmed.

## Recommended Actions
- Block offending IP addresses
- Disable root login over SSH
- Enforce key-based authentication
- Implement fail2ban

