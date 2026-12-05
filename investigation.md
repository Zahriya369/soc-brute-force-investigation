# SOC Investigation: Authentication Anomalies

## 1. Investigation Summary

This investigation analyzes 27 authentication events to identify suspicious login activity and potential brute-force behavior.

The primary investigation target is the account `j.smith`, which experienced repeated failed authentication attempts from a single source IP address.

## 2. Evidence Reviewed

- Dataset: `sample_authentication_logs.csv`
- Total events: 27
- Failed login events: 24
- Successful login events: 3

## 3. Primary Finding

**Account:** j.smith  
**Source IP:** 10.20.5.14  
**Hostname:** workstation-22  
**Failed attempts:** 20  
**Successful attempts:** 1

The dataset shows two clusters of failed login attempts:

- First cluster: 10 failed attempts between 09:00:12 and 09:01:38 UTC.
- A successful login occurred at 09:02:04 UTC.
- Second cluster: 10 failed attempts between 09:31:17 and 09:32:49 UTC.

## 4. Analysis

Repeated authentication failures followed by a successful login may indicate a brute-force attempt or another authentication-related issue.

The repeated activity from the same source IP and account is suspicious.

However, the available evidence doesn't establish whether the activity was malicious, whether credentials were compromised, or who controlled the source IP.

## 5. Additional Observations

- Account `m.lee` experienced one failure followed by a successful login.
- Account `a.patel` experienced three failed login events, including an account lockout.
- Service account `svc_backup` recorded one successful login.

## 6. Recommended Investigation Steps

1. Determine whether the source IP belongs to an authorized workstation.
2. Review additional authentication and endpoint logs.
3. Verify whether the successful login was legitimate.
4. Check for unusual activity following the successful authentication.
5. Contact the affected account owner if necessary.

## 7. Conclusion

The activity associated with `j.smith` represents a suspicious authentication pattern requiring further investigation.

The available evidence is consistent with possible brute force behavior, but additional telemetry is required to confirm malicious activity.

**Classification:** Suspicious authentication activity  
**Investigation status:** Further investigation required  
**Data type:** Educational dataset

## Disclaimer

This investigation uses simulated authentication logs created for educational and cybersecurity portfolio purposes. The activity does not represent a real-world security incident, actual organization, or actual user account.
