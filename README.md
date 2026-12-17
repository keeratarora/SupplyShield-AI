# SupplyShield AI

## Intelligent Supply Chain Risk Management System

**Institution:** Northeastern University  
**Course:** Interactive System Design and Web Development  
**Assessment:** Signature Final Assessment 2 – Group Application Development  
**Intermediate Submission:** December 15, 2026  
**Production Deployment:** December 17, 2026  
**Final Submission:** December 18, 2026  
**Release Version:** v1.0  
**Project Status:** Published and Operational

## Project Links

| Resource | Link |
|---|---|
| Published Web Application | [Launch SupplyShield AI](https://feathery-juncture-production.weweb.io) |
| LCNC Development Workspace | [WeWeb Workspace](https://feathery-juncture-editor.weweb.io) |
| Version Control Repository | [GitHub Repository](https://github.com/keeratarora/SupplyShield-AI) |

## Project Overview

SupplyShield AI is a low-code web application designed to support supplier risk monitoring, inventory management, disruption monitoring and informed operational decision-making.

The application addresses supply chain vulnerabilities by consolidating supplier information, inventory thresholds, disruption advisories, external weather information and AI-enabled risk analysis into a centralized operational dashboard.

The solution integrates frontend design, database connectivity, REST API services and multitier architecture to address a real-world supply chain management problem.

## Team Members

| Name | Responsibility |
|---|---|
| Keerat Arora | Front-End and UX Lead |
| Arjun Amballavatta Kottayi | Back-End, Database, API and AI Integration Lead |

## Technology Stack

- **WeWeb:** Frontend development, user interface, native database services, authentication and server-side application workflows.
- **Supabase:** PostgreSQL relational database, inventory records, database triggers and Row-Level Security.
- **Open-Meteo:** External weather REST API integration.
- **AI Supplier Risk Copilot:** Advisory decision support and supplier risk analysis.
- **GitHub:** Project documentation, version history and development evidence.

## System Architecture

SupplyShield AI follows a multitier architecture comprising three primary layers:

### Presentation Layer

The WeWeb frontend provides an interactive executive dashboard, supplier directory, inventory monitoring, disruption advisories, weather information and AI Copilot interface.

### Application Layer

WeWeb server-side workflows and REST API endpoints manage application logic, authentication, role-based permissions, data retrieval and inventory operations.

### Data Layer

A hybrid database architecture integrates WeWeb native database services for supplier and disruption information with Supabase PostgreSQL for inventory products, inventory alerts and related risk views.

This separation supports maintainability, controlled data access and modular application development.

## Project Features

- Centralized executive risk dashboard
- Supplier risk monitoring and filtering
- Inventory threshold monitoring
- Automated low-stock alerts
- Disruption advisories and mitigation recommendations
- Weather-based logistics risk monitoring
- AI-enabled supplier risk analysis
- Authenticated application access
- Admin and standard-user interface controls
- Manual data refresh
- Server-side REST API workflows
- Automated inventory alert management

## Production Dashboard Results

The following values were observed during production validation on December 17, 2026:

| Performance Indicator | Observed Result |
|---|---|
| Monitored Suppliers | 8 |
| High-Risk and Critical Suppliers | 3 |
| Composite Risk Score | 53.1/100 |
| Monitored Annual Spend | $99.5 million |
| Active Disruption Advisories | 4 |
| Monitored Inventory Products | 4 |
| Low-Stock Products | 2 |
| Active Inventory Alerts | 2 |
| Weather Monitoring Hubs | 4 |

These values represent the application's project dataset at the time of testing and may change following data updates.

## Database and Inventory Automation

Supabase PostgreSQL supports inventory data management and automated alert generation.

The inventory monitoring trigger evaluates product stock against configured reorder thresholds. It creates or updates low-stock alerts when inventory falls below the reorder point and resolves alerts when inventory levels recover.

Database validation identified four inventory products, including two low-stock products, consistent with the application dashboard.

The hybrid database design separates supplier and disruption information from inventory-related records.

## Security and Access Control

The application incorporates multiple security mechanisms:

- Authentication for protected dashboard access.
- Supabase Row-Level Security for inventory-related tables.
- Authenticated database read policies.
- Restricted direct database write access.
- Role-specific interface controls.
- Admin authorization configured for protected write workflows.
- Server-side application workflows for controlled operations.

Unauthenticated production visitors are redirected to the login page. Admin and standard-user interface behavior was tested, including the visibility of privileged inventory controls.

Direct rejection of unauthorized write requests at the WeWeb API endpoint remains a final verification item.

## Testing and Validation

The application underwent database, interface, authentication and production testing.

| Test Area | Result |
|---|---|
| Database connectivity | Passed |
| Inventory threshold validation | Passed |
| Dashboard metric reconciliation | Passed |
| Supabase unauthenticated data access | Restricted |
| Supabase direct authenticated update test | Restricted |
| Inventory trigger configuration | Verified |
| Admin and standard-user interface controls | Passed |
| REST API and data retrieval functionality | Passed |
| Weather monitoring functionality | Passed |
| AI Copilot functionality | Passed |
| Production deployment | Successful |
| Unauthenticated production page access | Redirected to login |
| Authenticated production dashboard | Passed |
| Production functional checks | Passed |
| Direct unauthorized WeWeb write endpoint test | Final confirmation pending |

Functional results reflect the team's application testing and observed production behavior.

## Problem Solving and Troubleshooting

The development process included investigation and validation of several technical challenges:

- Database retrieval and application data-loading behavior.
- Inventory threshold calculations and dashboard consistency.
- Supplier record differences between WeWeb and Supabase.
- Database Row-Level Security and access policies.
- Inventory trigger configuration and duplicate-trigger prevention.
- Role-based interface visibility and authorization configuration.
- Production deployment and authentication behavior.

These investigations supported the final implementation and helped establish consistency between the development environment and the published application.

## Responsible AI and Ethical Considerations

The AI Supplier Risk Copilot provides advisory decision support rather than autonomous authority over consequential business decisions.

Generated recommendations should be independently reviewed by authorized users before implementation.

The project emphasizes:

- Human oversight of AI-generated recommendations.
- Responsible handling of supplier and inventory information.
- Authentication and controlled data access.
- Awareness of AI inaccuracies and limitations.
- Transparency in risk assessment and operational recommendations.

## Repository Contents

This repository contains project documentation and development evidence, including:

- Technical and architecture report
- Group presentation
- System architecture diagram
- Entity-relationship diagram
- REST API integration diagram
- AI decision workflow
- Database and application testing evidence
- Development and deployment screenshots
- Version history documentation

## Final Release

**Version:** v1.0  
**Deployment Date:** December 17, 2026  
**Release Status:** Successfully Published

SupplyShield AI has been deployed to the WeWeb production environment. Production authentication, dashboard loading and application functionality have been tested.

The published application is accessible through its production URL and requires authentication to access protected dashboard information.

## Application Access

1. Open the published SupplyShield AI website.
2. Sign in using an authorized account.
3. Access the executive dashboard and available application features.

Academic evaluation credentials are provided separately through a private submission channel. Passwords, API keys and sensitive database credentials are not included in this public repository.

## Future Improvements

Potential future enhancements include:

- Expanded automated supplier risk data collection.
- Advanced predictive inventory analytics.
- Additional external disruption data sources.
- Enhanced AI recommendation explainability.
- Expanded automated security and regression testing.
- Improved authentication page branding.
- Enhanced operational reporting and notifications.

## Academic Purpose

SupplyShield AI was developed as part of Northeastern University's Signature Final Assessment 2: Group Application Development.

The project demonstrates the practical application of low-code development, relational databases, REST API integration, multitier architecture, responsible AI, application security, troubleshooting and production deployment.

**SupplyShield AI – Version 1.0 | December 2026**
