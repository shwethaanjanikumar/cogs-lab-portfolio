# Post-Incident Report (PIR)
**Incident ID:** INC-2026-0408-001
**Date:** 2026-04-08
**Severity:** P2
**Status:** Resolved
cat > PIR-2026-04-08-MFA-Bulk-Failure.md <<'EOF'
# Post-Incident Report (PIR)
**Incident ID:** INC-2026-0408-001
**Date:** 2026-04-08
**Severity:** P2
**Status:** Resolved
## Incident Summary
On April 8 2026, an MFA SMS OTP failure affected 25 finance department users. SMS and OTPs were rejected by Kaleyra, while email OTPs continued working. The issue was escalated to the L2 team which identified a flagged sender ID. A backup sender ID was activated thus restoring SMS OTP delivery. The customer confirmed successful authentication and the incident was resolved.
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
The Kaleyra sender ID was flagged by the carrier, causing SMS OTP messages to be rejected for all 25 affected users.

## Impact Assessment
- Users affected: 25
- Duration: 2 hours 30 minutes
- Business impact:25 users were unable to log in using SMS OTP delaying access to business applications and potentially affecting financial transactions.
cat > PIR-2026-04-08-MFA-Bulk-Failure.md <<'EOF'
# Post-Incident Report (PIR)
**Incident ID:** INC-2026-0408-001
**Date:** 2026-04-08
**Severity:** P2
**Status:** Resolved
cat > PIR-2026-04-08-MFA-Bulk-Failure.md <<'EOF'
# Post-Incident Report (PIR)
**Incident ID:** INC-2026-0408-001
**Date:** 2026-04-08
**Severity:** P2
**Status:** Resolved
## Incident Summary
On April 8 2026, an MFA SMS OTP failure affected 25 finance department users. SMS and OTPs were rejected by Kaleyra, while email OTPs continued working. The issue was escalated to the L2 team which identified a flagged sender ID. A backup sender ID was activated thus restoring SMS OTP delivery. The customer confirmed successful authentication and the incident was resolved.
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
The Kaleyra sender ID was flagged by the carrier, causing SMS OTP messages to be rejected for all 25 affected users.

## Impact Assessment
- Users affected: 25
- Duration: 2 hours 30 minutes
- Business impact:25 users were unable to log in using SMS OTP delaying access to business applications and potentially affecting financial transactions.


## Resolution Steps
1. Checked the Kaleyra dashboard and identified REJECTED status codes for the affected phone numbers.
2. Escalated the issue to the L2 support team, which identified the flagged sender ID and activated a backup sender ID to restore SMS OTP delivery.

cat > PIR-2026-04-08-MFA-Bulk-Failure.md <<'EOF'
# Post-Incident Report (PIR)
**Incident ID:** INC-2026-0408-001
**Date:** 2026-04-08
**Severity:** P2
**Status:** Resolved
cat > PIR-2026-04-08-MFA-Bulk-Failure.md <<'EOF'
# Post-Incident Report (PIR)
**Incident ID:** INC-2026-0408-001
**Date:** 2026-04-08
**Severity:** P2
**Status:** Resolved
## Incident Summary
On April 8 2026, an MFA SMS OTP failure affected 25 finance department users. SMS and OTPs were rejected by Kaleyra, while email OTPs continued working. The issue was escalated to the L2 team which identified a flagged sender ID. A backup sender ID was activated thus restoring SMS OTP delivery. The customer confirmed successful authentication and the incident was resolved.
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
The Kaleyra sender ID was flagged by the carrier, causing SMS OTP messages to be rejected for all 25 affected users.

## Impact Assessment
- Users affected: 25
- Duration: 2 hours 30 minutes
- Business impact:25 users were unable to log in using SMS OTP delaying access to business applications and potentially affecting financial transactions.
cat > PIR-2026-04-08-MFA-Bulk-Failure.md <<'EOF'
# Post-Incident Report (PIR)
**Incident ID:** INC-2026-0408-001
**Date:** 2026-04-08
**Severity:** P2
**Status:** Resolved
cat > PIR-2026-04-08-MFA-Bulk-Failure.md <<'EOF'
# Post-Incident Report (PIR)
**Incident ID:** INC-2026-0408-001
**Date:** 2026-04-08
**Severity:** P2
**Status:** Resolved
## Incident Summary
On April 8 2026, an MFA SMS OTP failure affected 25 finance department users. SMS and OTPs were rejected by Kaleyra, while email OTPs continued working. The issue was escalated to the L2 team which identified a flagged sender ID. A backup sender ID was activated thus restoring SMS OTP delivery. The customer confirmed successful authentication and the incident was resolved.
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
The Kaleyra sender ID was flagged by the carrier, causing SMS OTP messages to be rejected for all 25 affected users.

## Impact Assessment
- Users affected: 25
- Duration: 2 hours 30 minutes
- Business impact:25 users were unable to log in using SMS OTP delaying access to business applications and potentially affecting financial transactions.


## Resolution Steps
1. Checked the Kaleyra dashboard and identified REJECTED status codes for the affected phone numbers.
2. Escalated the issue to the L2 support team, which identified the flagged sender ID and activated a backup sender ID to restore SMS OTP delivery.

## Prevention Actions
- Configure automatic alerts for bulk SMS OTP delivery failures — Owner: L2 Support Team — Due: 15/4/2026
- Maintain and periodically test a backup SMS sender ID — Owner: MFA Engineering Team — Due: 18/4/2026

## Open Items
- Create one KB article documenting SMS OTP delivery failures, Kaleyra REJECTED status codes,troubleshooting, and recovery steps — Owner: L2 Support Team — Due: 20/4/2026
