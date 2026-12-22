# Post-Incident Report (PIR)

**Incident ID:** INC-2026-0408-001  
**Date:** 2026-04-08  
**Severity:** P2  
**Status:** Resolved

## Incident Summary

On April 8, 2026, an MFA SMS OTP failure affected 25 users. SMS OTP messages were rejected by Kaleyra, while email OTP continued working. The L2 team identified a flagged sender ID and activated a backup sender ID. The customer confirmed successful authentication, and the incident was resolved.

## Timeline

| Time (IST) | Event |
|---|---|
| 09:15 | Customer reported MFA failure for 25 users |
| 09:18 | Ticket #1001 created — Priority P2 |
| 09:20 | First response sent to customer |
| 09:35 | Kaleyra dashboard checked — REJECTED codes confirmed |
| 10:30 | Issue escalated to L2 |
| 11:30 | L2 identified flagged Kaleyra sender ID |
| 11:40 | Backup sender ID activated |
| 11:45 | Customer confirmed OTP working |

## Root Cause

The Kaleyra sender ID was flagged by the carrier, causing SMS OTP messages to be rejected for all 25 affected users.

## Impact Assessment

- **Users affected:** 25
- **Duration:** 2 hours 30 minutes
- **Business impact:** Users were unable to log in using SMS OTP, delaying access to business applications. Email OTP remained available as an alternative.

## Resolution Steps

1. Checked the Kaleyra dashboard and identified REJECTED status codes for the affected phone numbers.
2. Escalated the issue to the L2 support team, which identified the flagged sender ID and activated a backup sender ID to restore SMS OTP delivery.

## Prevention Actions

- Configure automatic alerts for bulk SMS OTP delivery failures — Owner: L2 Support Team — Due: 15/04/2026
- Maintain and periodically test a backup SMS sender ID — Owner: MFA Engineering Team — Due: 18/04/2026

## Open Items

- Create one KB article documenting SMS OTP delivery failures Kaleyra REJECTED status codes, sender ID troubleshootin
g, and recovery steps — Owner: L2 Support Team — Due: 20/04/2026
