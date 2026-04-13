# Security Baseline (CIS / NIST Aligned)

## Overview
This repository provides a high-level security framework aligned with CIS Controls and NIST guidelines for enterprise IT environments.

## Security Domains

### Identity & Access Management
- MFA enforcement
- Least privilege access
- Conditional Access policies

### Endpoint Security
- OS patching strategy
- Endpoint protection standards
- Device compliance enforcement

### Network Security
- Segmentation (VLANs)
- Firewall policy structure
- Secure remote access

### Logging & Monitoring
- Centralized logging strategy
- SIEM integration concepts
- Alerting thresholds

### Vulnerability Management
- Regular scanning procedures
- Risk prioritization framework
- Remediation tracking

### Incident Response Plan
1. Identification
2. Containment
3. Eradication
4. Recovery
5. Lessons Learned

## Compliance Alignment
- CIS Critical Security Controls
- NIST Cybersecurity Framework
- HIPAA (where applicable)

## Business Impact
- Reduced attack surface
- Faster incident response
- Improved compliance readiness

```mermaid
flowchart LR
    A[Users] --> B[Identity & Access Management]
    B --> C[MFA]
    B --> D[RBAC]

    A --> E[Endpoints]
    E --> F[Patch Management]
    E --> G[Endpoint Protection]

    A --> H[Network]
    H --> I[Firewalls]
    H --> J[VLAN Segmentation]

    K[Logging & Monitoring] --> L[SIEM]
    L --> M[Incident Response]

    M --> N[Containment]
    M --> O[Recovery]
```
