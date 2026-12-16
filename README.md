# Software Metrics-Based Quality Assessment and Improvement of Jenkins

## 1. Project Overview

This project evaluates the software quality and maintainability of **Jenkins**, an open-source automation server, using established software metrics.

The study compares two Jenkins Long-Term Support (LTS) versions to examine changes in code quality, object-oriented design, testing effectiveness, requirements management, and project performance.

The purpose is to identify quality issues, understand changes between versions, and recommend practical improvements based on collected evidence.

## 2. Project Objectives

- Assess the internal code quality and maintainability of Jenkins.
- Evaluate software quality and testing effectiveness.
- Analyze requirements changes and project control.
- Compare selected software metrics across two Jenkins versions.
- Identify potential weaknesses and recommend improvements.

## 3. Versions Under Study

| Version | Role | Release Date |
|---|---|---|
| Jenkins 2.479.1 LTS | Baseline version | October 30, 2024 |
| Jenkins 2.492.1 LTS | Comparison version | February 5, 2025 |

## 4. Measurement Areas

The project investigates five groups of software metrics:

1. **Size and Complexity:** LOC, Cyclomatic Complexity, Halstead Metrics, Maintainability Index, and Function Points.
2. **Object-Oriented Metrics:** WMC, DIT, NOC, CBO, RFC, and LCOM.
3. **Software Quality:** Defect Density, MTTR, Defect Removal Efficiency, Test Coverage, Test Pass Rate, and Code Duplication.
4. **Requirements and Change Management:** Requirements Volatility, Requirement Stability, Change Request Closure Rate, Change Implementation Time, Change Impact, and Traceability Coverage.
5. **Cost and Effort:** Review Efficiency, Effort Estimate, Schedule Variance, and Cost Variance.

A total of **27 metrics** will be investigated.

## 5. Methodology

The project will use a metrics-based comparative assessment approach.

Data will be collected from Jenkins source code, Git history, issue tracking records, release information, automated tests, and other relevant project evidence.

Appropriate analysis tools and scripts will be used to calculate and organize the metrics. Each metric will be documented with its data source, calculation method, results, and limitations.

No metric values will be assumed or fabricated. Where data is unavailable, the limitation and any necessary assumptions will be documented.

## 6. Tools and Technologies

Proposed tools include:

- Git and GitHub
- SonarQube
- CKJM
- MetricsReloaded
- Python scripts
- Spreadsheet and visualization tools

The final tools will depend on the availability and suitability of each tool for the selected metrics.

## 7. Team Members

| No. | Name |
|---|---|
| 1 | Mahider Abebaw |
| 2 | Meklit Anteneh |
| 3 | Tamer Getaw |
| 4 | Lidiya Getaneh |

## 8. Repository Structure

```text
jenkins-software-metrics-analysis/
├── README.md
├── data/
│   ├── defects/
│   ├── eligibility/
│   ├── git-history/
│   ├── requirements-changes/
│   ├── version-2.479.1/
│   └── version-2.492.1/
├── docs/
├── metrics/
│   ├── cost-effort/
│   ├── object-oriented/
│   ├── quality/
│   ├── requirements/
│   └── size-complexity/
├── presentation/
├── reports/
├── scripts/
└── visualizations/
```

## 9. Project Status

**Current phase:** Project workspace setup.

Project eligibility verification and approval will be completed before detailed metric collection and analysis.

## 10. Repository

GitHub: https://github.com/Tamir-19/jenkins-software-metrics-analysis
