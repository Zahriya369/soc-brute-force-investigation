# Security Incident Report

## Incident Information

| Field | Details |
|---|---|
| Incident ID | SOC-2026-001 |
| Incident Type | Suspicious Authentication Activity |
| Severity | Medium (provisional) |
| Status | Further Investigation Required |
| Environment | Simulated corporate environment |
| Analyst | SOC Analyst |

## Executive Summary

An investigation of simulated authentication logs identified repeated failed login attempts targeting the account `j.smith`.

Twenty failed authentication events originated from source IP address `10.20.5.14`. A successful login was recorded after the first cluster of failures, followed by another cluster of failed attempts.

This activity is consistent with a possible brute-force attack. However, the available evidence does not independently confirm malicious intent or account compromise.

## Key Evidence

- Target account: `j.smith`
- Source IP: `10.20.5.14`
- Affected host: `workstation-22`
- Failed login events: 20
- Successful login events: 1

## Incident Timeline (UTC)

| Time | Event |
|---|---|
| 09:00:12–09:01:38 | Ten failed login attempts |
| 09:02:04 | Successful login |
| 09:31:17–09:32:49 | Ten additional failed login attempts |

## Risk Assessment

Repeated authentication failures followed by a successful login may indicate attempted credential guessing.

Potential risks include unauthorized account access and exposure of organizational resources.

The actual impact cannot be determined from the available dataset.

## Recommended Response

1. Verify whether the source IP belongs to an authorized device.
2. Contact the account owner to validate the successful login.
3. Review endpoint and authentication logs for additional suspicious activity.
4. Check for unusual account activity following successful authentication.
5. Reset credentials if compromise is confirmed.
6. Enable multifactor authentication.
7. Review account lockout and authentication monitoring policies.

## Final Assessment

The activity is classified as suspicious authentication behavior requiring further investigation.

The evidence supports investigating possible brute-force activity, but does not establish a confirmed compromise.

**Report classification:** Simulated SOC investigation  
**Final status:** Further investigation required

## Disclaimer

This report was produced using simulated authentication data for cybersecurity education and portfolio demonstration. No real organization or user account was involved.
