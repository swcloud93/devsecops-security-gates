# DevSecOps — Automated CI/CD Security Gates
## Project Overview

This project demonstrates the integration of automated vulnerability scanning and security policy enforcement within a CI/CD workflow using GitHub Actions and Trivy.

The objective is to identify vulnerable software dependencies early in the software development lifecycle, enforce security requirements and validate successful vulnerability remediation.

## Project Objectives

- Implement shift-left security practices.- Integrate Software Composition Analysis (SCA) into a CI workflow.- Detect known vulnerabilities in third-party dependencies.- Enforce automated security gates.- Perform and validate vulnerability remediation.

## Tools and Technologies

Technology| PurposeGit| Version controlGitHub| Source code managementGitHub Actions| Workflow automationTrivy| Vulnerability scanningPython| Dependency ecosystemYAML| Workflow configurationCursor| Development environmentPowerShell| Command-line operations

## Workflow Architecture

```mermaid
flowchart TD
    A[Developer commits and pushes code] --> B[GitHub Repository]
    B --> C[GitHub Actions]
    C --> D[Trivy Vulnerability Scan]
    D --> E{Security Gate}
    E -->|HIGH or CRITICAL findings| F[Workflow Fails]
    F --> G[Investigation and Remediation]
    G -->|Commit and push fix| B
    E -->|No blocking findings| H[Workflow Passes]

    style F fill:#dc2626,color:#fff
    style H fill:#16a34a,color:#fff
    style E fill:#d97706,color:#fff
```

## Security Policy

The pipeline is configured to fail when Trivy identifies HIGH or CRITICAL severity vulnerabilities.
- Scan type: Filesystem- Scanner: Vulnerabilities- Severity threshold: HIGH and CRITICAL- Exit-code configuration: 1


## Vulnerability Identified

Attribute| DetailsDependency| requestsVulnerable version| 2.19.1CVE| CVE-2018-18074Severity| HIGHFirst fixed version| 2.20.0Remediated version| 2.34.2
The identified vulnerability could expose authentication credentials under certain HTTPS-to-HTTP redirect conditions.
Remediation was performed by manually upgrading the affected dependency while keeping the automated security gate enabled.

## Testing and Validation

Test| Vulnerabilities| Exit-code setting| ResultInitial detection| 1| 0| PassedSecurity enforcement| 1| 1| FailedPost-remediation scan| 0| 1| Passed
The final scan confirmed zero HIGH or CRITICAL vulnerability findings within the configured scan scope.

## Workflow Execution Evidence

- "Run 1 — Vulnerability detection" (https://github.com/swcloud93/devsecops-security-gates/actions/runs/47605308711)- "Run 2 — Security gate enforcement" (https://github.com/swcloud93/devsecops-security-gates/actions/runs/47607131841)- "Run 3 — Successful remediation" (https://github.com/swcloud93/devsecops-security-gates/actions/runs/47608610572)

## Lessons Learned

- The difference between vulnerability detection and security enforcement.- How exit-code configuration influences pipeline behaviour.- How to interpret vulnerability scan results.- How to remediate vulnerable software dependencies.- How to validate remediation without weakening security controls.- How to troubleshoot Git, directory navigation and connectivity issues.

## Project Limitations

This project is a controlled dependency-security lab rather than a complete application deployment pipeline.
Remediation is performed manually. Dedicated alerting, comprehensive transitive dependency coverage, application testing and pull request merge protection have not been implemented.

## Future Improvements

- Automated dependency update pull requests using Dependabot or Renovate.- Slack and Jira security notifications.- Required pull request security checks.- Scheduled vulnerability scanning.- Software Bill of Materials (SBOM) generation.- Integration of SAST and container security scanning.- Pinning third-party GitHub Actions to verified commit hashes.

## Project Status

Technical implementation completed and validated on 6 December 2026.
Developed as part of an ongoing DevSecOps and AI Security Engineering development programme.