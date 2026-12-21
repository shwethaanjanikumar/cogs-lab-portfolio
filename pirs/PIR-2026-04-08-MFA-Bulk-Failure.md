# Post-Incident Report (PIR)
**Incident ID:** INC-2026-0408-001
**Date:** 2026-04-08
**Severity:** P2
**Status:** Resolved
## Incident Summary
On April 8 2026 at 9:15 IST, 25 users in the finance department of a financial institution were unable to receive SMS and OTPs while logging into the MFA system. Investigation of the Kaleyra dashboard showed REJECTED status codes for all affected numbers. The issue was escalated to L2, who identified the Kaleyra sender ID as flagged. A backup sender ID was activated and the customer confirmed that OTP delivery started working at 11:45 IST.
## Timeline
| Time (IST) | Event |
|------------|-------|
| 09:15 | Customer reported MFA failure for 25 users |
| 09:18 | Ticket #1001 created — priority P2 |
| 09:20 | First response sent to customer |
| 09:35 | Kaleyra checked — REJECTED codes confirmed |
| 10:30 | Escalated to L2 |
| 11:30 | L2 identified: Kaleyra sender ID flagged |
| 11:40 | Backup sender ID activated |
| 11:45 | Customer confirmed OTP working |

## Root Cause
cat > PIR-2026-04-08-MFA-Bulk-Failure.md <<'EOF'
# Post-Incident Report (PIR)
**Incident ID:** INC-2026-0408-001
**Date:** 2026-04-08
**Severity:** P2
**Status:** Resolved
## Incident Summary
On April 8 2026 at 9:15 IST, 25 users in the finance department of a financial institution were unable to receive SMS and OTPs while logging into the MFA system. Investigation of the Kaleyra dashboard showed REJECTED status codes for all affected numbers. The issue was escalated to L2, who identified the Kaleyra sender ID as flagged. A backup sender ID was activated and the customer confirmed that OTP delivery started working at 11:45 IST.
## Timeline
| Time (IST) | Event |
|------------|-------|
| 09:15 | Customer reported MFA failure for 25 users |
| 09:18 | Ticket #1001 created — priority P2 |
| 09:20 | First response sent to customer |
| 09:35 | Kaleyra checked — REJECTED codes confirmed |
| 10:30 | Escalated to L2 |
| 11:30 | L2 identified: Kaleyra sender ID flagged |
| 11:40 | Backup sender ID activated |
| 11:45 | Customer confirmed OTP working |

## Root Cause
The incident was caused by the Kaleyra sender ID being flagged at the carrier level thus resulting in SMS OTP messages being rejected for all 25 affected phone numbers. The rejection prevented users from receiving authentication codes through SMS, while email OTP authentication remained functional.


## Impact Assessment
- Users affected: 25
- Duration: 2 hours 30 minutes
cat > PIR-2026-04-08-MFA-Bulk-Failure.md <<'EOF'
# Post-Incident Report (PIR)
**Incident ID:** INC-2026-0408-001
**Date:** 2026-04-08
**Severity:** P2
**Status:** Resolved
## Incident Summary
On April 8 2026 at 9:15 IST, 25 users in the finance department of a financial institution were unable to receive SMS and OTPs while logging into the MFA system. Investigation of the Kaleyra dashboard showed REJECTED status codes for all affected numbers. The issue was escalated to L2, who identified the Kaleyra sender ID as flagged. A backup sender ID was activated and the customer confirmed that OTP delivery started working at 11:45 IST.
## Timeline
| Time (IST) | Event |
|------------|-------|
| 09:15 | Customer reported MFA failure for 25 users |
| 09:18 | Ticket #1001 created — priority P2 |
| 09:20 | First response sent to customer |
| 09:35 | Kaleyra checked — REJECTED codes confirmed |
| 10:30 | Escalated to L2 |
| 11:30 | L2 identified: Kaleyra sender ID flagged |
| 11:40 | Backup sender ID activated |
| 11:45 | Customer confirmed OTP working |

## Root Cause
cat > PIR-2026-04-08-MFA-Bulk-Failure.md <<'EOF'
# Post-Incident Report (PIR)
**Incident ID:** INC-2026-0408-001
**Date:** 2026-04-08
**Severity:** P2
**Status:** Resolved
## Incident Summary
On April 8 2026 at 9:15 IST, 25 users in the finance department of a financial institution were unable to receive SMS and OTPs while logging into the MFA system. Investigation of the Kaleyra dashboard showed REJECTED status codes for all affected numbers. The issue was escalated to L2, who identified the Kaleyra sender ID as flagged. A backup sender ID was activated and the customer confirmed that OTP delivery started working at 11:45 IST.
## Timeline
| Time (IST) | Event |
|------------|-------|
| 09:15 | Customer reported MFA failure for 25 users |
| 09:18 | Ticket #1001 created — priority P2 |
| 09:20 | First response sent to customer |
| 09:35 | Kaleyra checked — REJECTED codes confirmed |
| 10:30 | Escalated to L2 |
| 11:30 | L2 identified: Kaleyra sender ID flagged |
| 11:40 | Backup sender ID activated |
| 11:45 | Customer confirmed OTP working |

## Root Cause
The incident was caused by the Kaleyra sender ID being flagged at the carrier level thus resulting in SMS OTP messages being rejected for all 25 affected phone numbers. The rejection prevented users from receiving authentication codes through SMS, while email OTP authentication remained functional.


## Impact Assessment
- Users affected: 25
- Duration: 2 hours 30 minutes
- Business impact: Affected employees were unable to complete MFA authentication through SMS disrupting access to corporate applications and potentially delaying finance-related operations.

## Resolution Steps
1. Checked the Kaleyra dashboard and identified REJECTED status codes for all 25 affected phone numbers.
2. Escalated the issue to the L2 support team for further investigation.
3. L2 identified that the Kaleyra sender ID had been flagged.
4. Activated a backup sender ID for SMS OTP delivery.
5. Asked the customer to test and confirmed successful OTP delivery at 11:45 IST

## Prevention Actions
1. Configure automatic alerts for bulk SMS OTP delivery failures and REJECTED status codes.
2. Maintain a backup SMS sender ID to prevent authentication disruptions if the primary sender ID is flagged.

## Prevention Actions
- [ ] Configure automatic alerts for bulk SMS OTP delivery failures — Owner: L2 Support Team — Due: 15/4/2026
- [ ] Maintain and periodically test a backup SMS sender ID — Owner: MFA Engineering Team — Due: 18/4/2-2026

## Open Items
- [ ] KB article to be written on SMS OTP failures and Kaleyra sender ID troubleshooting — Owner: L2 Support Team — Due: 20/4/2026

