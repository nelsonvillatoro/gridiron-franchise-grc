# Access Control Policy (Gridiron Franchise, fictional)

**Owner:** IT Director | **Review:** yearly | **Maps to:** NIST CSF 2.0 PR.AA, PCI DSS v4.0 Req. 7 and 8

## Purpose
Make sure only the right people have the right access, for the right reason, for as long as they need it.

## Principles
1. **Least privilege.** Access is limited to what the job requires.
2. **Unique IDs.** Every person has their own account. No shared accounts for people.
3. **Segregation of duties.** One person cannot both set up and approve the same sensitive action (for example, create a vendor and approve its payment).

## Lifecycle
- **Joiner:** Manager submits an access request through the ticketing system. The system owner approves it. Access matches the role template.
- **Mover:** On a role change, the manager requests new access and old access is removed within 5 business days.
- **Leaver:** HR notifies IT on the termination date. All access is disabled the same day and the ticket is closed with evidence.

## Authentication
MFA is required for all remote access, all admin accounts, and any system that touches cardholder data.

## Reviews
System owners certify who has access to their systems every quarter. Admin and payment-system access is reviewed monthly. Reviewers document each removal and keep the evidence for audit.

## Exceptions
Exceptions need written approval from the system owner and the CISO, a reason, and an expiry date.
