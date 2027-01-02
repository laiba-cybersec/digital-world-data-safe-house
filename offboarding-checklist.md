# Employee Offboarding Checklist (SME / GRC Capstone)

Standardized access-revocation and asset-recovery checklist for [digital-world-data-safe-house], aligned with ISO/IEC 27001:2022 access-control practices.

## 1. Immediate Access Revocation (Within 1 Hour)
- [ ] Disable SSO / IdP account and revoke active refresh tokens/sessions.
- [ ] Remove membership from GitHub, cloud consoles, VPN, and shared drives.
- [ ] Rotate shared secrets, API keys, or deploy tokens the user could access.

## 2. Mail, Messaging & Ownership Transfer (Within 24 Hours)
- [ ] Convert mailbox to shared/archived state; set auto-responder if approved.
- [ ] Reassign open tickets, repositories, documents, and calendar invites.
- [ ] Export/preserve legal-hold or compliance records per retention policy.

## 3. Hardware & Physical Asset Recovery
- [ ] Collect laptop, badge, security keys, and mobile/MDM devices.
- [ ] Verify wipe/encryption status and record serial numbers in asset log.

## 4. Audit Sign-Off
- [ ] HR, IT/SecOps, and Manager timestamps recorded.
- [ ] Evidence linked to backup/access review log.

## Offboarding Flow Chart

```mermaid
flowchart TD
    START["Employee Exit Triggered"] --> H1["Within 1 Hour<br/>Disable SSO, Revoke Tokens & Rotate Keys"]
    H1 --> H24["Within 24 Hours<br/>Archive Mail, Reassign Tickets & Legal Hold"]
    H24 --> ASSET["Asset Recovery<br/>Collect Laptop, Badge, Keys & Verify Wipe"]
    ASSET --> SIGN["Audit Sign-Off<br/>HR, IT/SecOps & Manager Log"]
    SIGN --> LINK["Evidence Link<br/>ISO/IEC 27001:2022 Access Review"]
