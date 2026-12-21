**Business impact:** Affected employees were unable to complete MFA authentication through SMS, disrupting access to corporate applications and potentially delaying finance-related operations. Email OTP remained available as an alternative authentication method.
## Resolution Steps
1. Checked the Kaleyra dashboard and identified REJECTED status codes for all 25 affected phone numbers

2. Escalated the issue to the L2 support team for sender ID investigation.
3. L2 identified that the Kaleyra sender ID had been flagged.
4. Activated a backup sender ID for SMS OTP delivery.
5. Asked the customer to test authentication and confirmed successful OTP delivery at 11:45 IST.

## Prevention Actions
1. Configure automatic alerts for bulk SMS rejection failures in the Kaleyra dashboard.
- **Owner:** L2 Support Team
- **Due Date:** 2026-04-15

2. Maintain and regularly test a backup SMS sender ID to prevent OTP delivery disruptions if the primary sender ID is flagged.
 - **Owner:** MFA Engineering Team
- **Due Date:** 2026-04-18

## Open Items
- [ ] KB article to be written — Owner: L2 Support Team — Due: 2026-04-20
