# SupplyShield AI – Version History

**Institution:** Northeastern University  
**Course:** Interactive System Design and Web Development  
**Assessment:** Signature Final Assessment 2 – Group Application Development  
**Team Members:** Keerat Arora and Arjun Amballavatta Kottayi  
**Current Version:** v1.0  
**Production Deployment:** December 17, 2026  
**Final Submission:** December 18, 2026  
**Current Status:** Published and Operational

---

## Development History

### Version 0.1 – Project Planning and Requirements

- Identified supply chain risk management as the business problem.
- Defined project objectives and functional requirements.
- Established team responsibilities.
- Selected the low-code development approach.

### Version 0.2 – System Architecture and Design

- Selected WeWeb and Supabase as the primary development platforms.
- Designed the logical multitier system architecture.
- Defined supplier and inventory monitoring requirements.
- Established the initial dashboard design.

### Version 0.3 – Database Development

- Configured the Supabase PostgreSQL database.
- Established products, suppliers and inventory alerts tables.
- Incorporated the inventory risk view.
- Added product inventory records and reorder thresholds.

### Version 0.4 – Application Interface Development

- Developed the WeWeb dashboard.
- Added supplier risk indicators and inventory monitoring components.
- Incorporated disruption advisories and mitigation recommendations.
- Introduced administrator and standard-user interface controls.

### Version 0.5 – API and AI Integration

- Incorporated Open-Meteo weather integration.
- Introduced weather context for logistics risk monitoring.
- Introduced the AI Supplier Risk Copilot functionality.
- Established human oversight as a decision-support principle.
- Identified integration configurations requiring further validation.

### Version 0.6 – Security, Testing and Troubleshooting

- Reviewed Supabase Row-Level Security policies.
- Conducted reported anonymous and authenticated database access tests.
- Reviewed administrator and standard-user interface behavior.
- Identified database retrieval and refresh workflow issues.
- Validated inventory threshold calculations.
- Identified two low-stock products from four product records.

### Version 0.7 – Intermediate Submission

**Date:** December 15, 2026

- Updated the technical report.
- Updated the project presentation.
- Prepared system architecture and database diagrams.
- Documented REST API and decision-support workflows.
- Organized application screenshots and testing evidence.
- Documented security and ethical considerations.
- Established the GitHub project repository.
- Documented outstanding technical limitations and the final release plan.

**Status:** Intermediate submission completed.

### Version 0.8 – Database Validation and Technical Troubleshooting

**Date:** December 17, 2026

- Reviewed Supabase database tables, access policies and inventory-related views.
- Verified that Row-Level Security was enabled on products, suppliers and inventory alerts tables.
- Confirmed that anonymous database queries returned no protected records.
- Confirmed authenticated database read access.
- Tested direct authenticated product updates and confirmed that no rows were updated under the tested RLS configuration.
- Reviewed inventory monitoring trigger functions and execution settings.
- Confirmed that the active inventory trigger manages low-stock alerts.
- Verified that the legacy inventory alert trigger was disabled, reducing the risk of duplicate alert processing.
- Reconciled inventory product counts and low-stock dashboard indicators.
- Investigated differences between supplier records in WeWeb and Supabase.
- Identified the hybrid database architecture supporting supplier and inventory information.

#### Database Validation Results

| Validation Item | Observed Result |
|---|---|
| Supabase supplier records | 3 |
| WeWeb supplier records | 8 |
| Inventory product records | 4 |
| Low-stock products | 2 |
| Total inventory alert records | 9 |
| Active inventory alerts | 2 |
| Resolved inventory alerts | 7 |
| Anonymous access to protected Supabase records | Restricted |
| Direct authenticated product update | No rows updated |

The supplier record counts reflect separate data sources within the hybrid architecture rather than a requirement for identical supplier counts across both databases.

**Status:** Database validation completed for the tested operations.

### Version 0.9 – Application Integration and Final Functional Validation

**Date:** December 17, 2026

- Reviewed WeWeb server-side application workflows.
- Reviewed authentication requirements for protected data views.
- Reviewed Admin authorization configuration for protected write workflows.
- Verified administrator and standard-user interface behavior.
- Confirmed that privileged inventory controls were hidden from standard users.
- Tested unauthenticated dashboard access in the development environment.
- Validated supplier risk dashboard functionality.
- Tested inventory monitoring and alert displays.
- Tested data refresh workflows.
- Tested weather monitoring functionality.
- Tested AI Supplier Risk Copilot functionality.
- Prepared the application for production deployment.

#### Functional Validation Results

| Test Area | Result |
|---|---|
| Dashboard data loading | Passed |
| Supplier directory | Passed |
| Inventory monitoring | Passed |
| Inventory alert display | Passed |
| Data refresh functionality | Passed |
| Weather monitoring | Passed |
| AI Copilot | Passed |
| Admin interface controls | Passed |
| Standard-user interface restrictions | Passed |
| Unauthenticated dashboard data visibility | Restricted |
| Direct unauthorized WeWeb write API request | Final confirmation pending |

Functional results reflect team-reported application testing and observed dashboard behavior.

**Status:** Core application functionality validated for deployment.

### Version 1.0 – Final Production Release

**Release Date:** December 17, 2026  
**Final Submission Date:** December 18, 2026  
**Release Status:** Successfully Published

#### Production Deployment

- Published SupplyShield AI through the WeWeb production environment.
- Completed the first production deployment.
- Confirmed successful frontend deployment and overall production publication.
- Established the production website URL.
- Verified website accessibility outside the development editor.
- Tested production access using an incognito browser session.
- Confirmed that unauthenticated visitors were redirected to the login page.
- Successfully authenticated and loaded the production dashboard.
- Verified consistency between production dashboard metrics and development testing.
- Completed team-reported production functional checks.
- Captured production deployment and application screenshots.
- Updated project documentation to reflect the published release.

#### Production Dashboard Results

| Performance Indicator | Observed Result |
|---|---|
| Monitored suppliers | 8 |
| High-risk and critical suppliers | 3 |
| Composite risk score | 53.1/100 |
| Monitored annual spend | $99.5 million |
| Active disruption advisories | 4 |
| Inventory products | 4 |
| Low-stock products | 2 |
| Active inventory alerts | 2 |
| Weather monitoring hubs | 4 |

These results represent the project dataset observed during final application testing.

#### Release Deliverables

- Published SupplyShield AI web application.
- LCNC development workspace.
- Technical and architecture documentation.
- Group presentation.
- Individual reflections submitted separately.
- System architecture and database diagrams.
- REST API integration documentation.
- AI decision-support workflow documentation.
- Security and database validation evidence.
- Production deployment screenshots.
- GitHub project documentation and version history.

#### Remaining Verification and Future Improvements

The application is published and operational. The following items remain appropriate for additional verification or future development:

- Direct testing of unauthorized requests to protected WeWeb write endpoints.
- Expanded responsive layout testing across devices.
- Additional automated regression and security testing.
- Improved login page branding.
- Expanded external supplier and disruption data integration.
- Enhanced AI recommendation explainability.
- Advanced predictive inventory analytics.

These items are documented transparently to distinguish completed functionality from additional verification and potential enhancements.

---

## Troubleshooting and Resolution Summary

| Technical Challenge | Investigation or Resolution | Outcome |
|---|---|---|
| Database retrieval issues | Reviewed data sources, protected views and refresh workflows | Application data loading passed functional testing |
| Supplier record differences | Investigated separate WeWeb and Supabase supplier records | Hybrid data sources identified |
| Inventory threshold consistency | Compared stock levels against reorder thresholds | Two low-stock products confirmed |
| Potential duplicate alert processing | Reviewed active and disabled inventory triggers | Active trigger configuration verified |
| Unauthorized database access | Tested anonymous and authenticated database operations | Restrictions confirmed for tested operations |
| Role-based interface visibility | Compared Admin and standard-user accounts | Privileged controls restricted in the interface |
| Production authentication | Tested published application in incognito mode | Login redirection and authenticated dashboard verified |
| Production deployment | Reviewed publishing logs and success confirmation | Application successfully published |

---

## Team Responsibilities

| Team Member | Assigned Responsibility |
|---|---|
| Keerat Arora | Front-end development, dashboard design and user experience |
| Arjun Amballavatta Kottayi | Back-end development, database, REST API and AI integration |
| Both Members | System integration, testing, troubleshooting and documentation |

## Version Control Statement

This document summarizes the project's development milestones retrospectively.

Version numbers 0.1 through 0.9 represent documented development stages rather than individual historical Git commits or published software releases.

GitHub version control was established on December 15, 2026. Subsequent documentation updates and project modifications are recorded through repository commits.

Version 1.0 represents the successful WeWeb production deployment completed on December 17, 2026.

## Project Links

| Resource | Link |
|---|---|
| Published Web Application | [SupplyShield AI Production](https://feathery-juncture-production.weweb.io) |
| LCNC Development Workspace | [WeWeb Editor](https://feathery-juncture-editor.weweb.io) |
| GitHub Repository | [SupplyShield AI Repository](https://github.com/keeratarora/SupplyShield-AI) |

## Final Project Status

**Version:** v1.0  
**Production Deployment:** Successful  
**Application Status:** Operational  
**Academic Submission:** December 18, 2026

SupplyShield AI demonstrates the integration of low-code frontend development, relational databases, REST API services, multitier architecture, inventory automation, authentication, responsible AI and production deployment.

---

**SupplyShield AI | Northeastern University | December 2026**
