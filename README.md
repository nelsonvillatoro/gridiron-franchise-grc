# Gridiron Franchise: GRC Portfolio Project

A personal portfolio project. "Gridiron Franchise" is a **fictional** NFL-style football organization (stadium, ticketing, fan app, merchandise, payment processing). It is not a real company and nothing here is client work.

The goal was to practice what a GRC analyst does on day one: identify risks, map them to frameworks, rate them, decide on treatment, and explain the result to non-technical leaders.

## Contents
| File | What it is |
|---|---|
| `risk-register.csv` | 12 risks with likelihood, impact, score, NIST CSF 2.0 and PCI DSS mapping, treatment, and owner |
| `access-control-policy.md` | Access Control Policy (joiner/mover/leaver, least privilege, reviews) |
| `vendor-risk-questionnaire.md` | Vendor risk assessment questionnaire |
| `executive-summary.md` | One-page summary for non-technical leaders |

## Method
Risk score = likelihood (1-5) x impact (1-5). 15+ is High, 8-14 Medium, under 8 Low. Control mapping uses NIST CSF 2.0 functions and PCI DSS v4.0 requirements.
