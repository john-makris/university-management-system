# Deployment Overview

[Project overview](../README.md) · [Application architecture](architecture.md) · [Engineering overview](engineering-overview.md) · [Academic background](academic-background.md)

[FlexUMS](https://auth.flexums.com/) is the protected portfolio demonstration environment for the original University Management System.

## Engineering timeline

| 2022 — Original academic application | 2026 — Portfolio deployment |
| --- | --- |
| Requirements, UML, relational design, backend and frontend implementation, application authentication and academic documentation | Portfolio documentation, architecture visualization, container orchestration, self-hosting, domain and HTTPS configuration, gateway access and private remote administration |

## Deployment architecture

[![Deployment architecture](../assets/diagrams/flexums-deployment-architecture.png)](../assets/diagrams/flexums-deployment-architecture.png)

[View the diagram at full resolution](../assets/diagrams/flexums-deployment-architecture.png). The diagram complements, rather than replaces, the original [full-stack application architecture](architecture.md).

## Self-hosted infrastructure

The demonstration environment runs on a Raspberry Pi with Ubuntu Linux. Docker and Docker Compose orchestrate the Angular frontend, Spring Boot backend and MySQL database.

## Web serving and HTTPS

Nginx provides reverse proxy functionality, HTTPS termination and request rate limiting. Let's Encrypt certificates and certificate renewal automation support HTTPS operation. Service exposure is restricted.

## Controlled demonstration access

Authelia provides an additional authentication gateway, separate from the original application-specific authentication and role authorization. Demonstration access is available upon owner approval. The four application demo accounts have been confirmed by the project owner.

To request demonstration access, contact [Ioannis Makris on LinkedIn](https://www.linkedin.com/in/ioannis-makris-fullstack-dev/). See the [Demo Access Guide](demo-access.md) for access instructions, application demo accounts and usage guidelines.

## Private remote administration

Tailscale supports private remote administration. OpenSSH with two-factor authentication is part of the administration approach. Detailed infrastructure configuration is intentionally omitted.

## Deployment engineering contribution

The deployment demonstrates application containerization, orchestration, self-hosting, HTTPS configuration, controlled access and remote infrastructure management. These activities are distinct from the original undergraduate software development.

## Verification and limitations

Functional deployment and external accessibility were reported verified by the deployment workstream. This documentation does not independently establish current availability, comprehensive application security, authorization enforcement, regression results or performance gains. The environment is intended for controlled portfolio demonstrations, not production use or unrestricted public access.
