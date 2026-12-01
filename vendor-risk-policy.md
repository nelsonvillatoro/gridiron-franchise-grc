# Vendor Risk Management Policy (Gridiron Franchise, fictional)

**Owner:** Procurement and CISO | **Review:** yearly | **Maps to:** NIST CSF 2.0 GV.SC, PCI DSS v4.0 Req. 12.8

## Purpose
Make sure vendors that touch fan, payment, or stadium systems are checked before they get access and monitored while they have it.

## Tiering
- **Tier 1 (critical):** handles card data or has admin access to core systems. Full assessment and annual review.
- **Tier 2:** handles fan personal data. Questionnaire and annual review.
- **Tier 3:** no sensitive data or system access. Basic check at onboarding.

## Before onboarding
1. Procurement records the vendor, the service, and the data involved.
2. The vendor completes the Vendor Risk Assessment Questionnaire.
3. Security reviews the answers and any SOC 2, ISO 27001, or PCI DSS evidence, then assigns a risk score.
4. High-risk vendors need CISO approval and a written remediation plan.

## Contract requirements
Security obligations, incident notice within 72 hours, right to audit, data return or deletion at exit, and a list of subprocessors.

## Access
Vendor accounts are named, approved by a system owner, protected by MFA, and given least privilege. Vendor access is reviewed quarterly and removed the day the contract ends.

## Ongoing monitoring
Reassess on the schedule for the tier, and sooner after an incident or major service change. Keep a vendor register with tier, owner, review date, and open issues.

## Exit
Disable access, confirm data return or deletion in writing, and close the vendor record.
