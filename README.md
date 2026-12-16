# Awesome-Database-Access-Control-IAM

## Top Database Access Control (IAM) Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Identity & Access Management (IAM), Zero-Trust Database Proxies, Short-Lived Certificate Auth, Privileged Access Management (PAM), Dynamic Credentials & Just-in-Time (JIT) Governance*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Database Access Control (IAM)**. These tools federate enterprise Identity Providers (OIDC/SAML/LDAP) directly with relational, NoSQL, and cloud warehouse infrastructure—replacing static database passwords with short-lived X.509 certificates, dynamic ephemeral credentials, Just-in-Time (JIT) Slack/Teams approval workflows, role-based access governance, and full SQL session auditing.



**Examples** include MongoDB Atlas Identity and Access Management (IAM), Okta, Microsoft Entra ID, Teleport Enterprise, StrongDM, CyberArk, Ping Identity, Auth0, SailPoint, and Saviynt (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for identity-aware zero-trust database proxies (`Teleport`, `HashiCorp Boundary`, `Hoop.dev`), open-source Identity Providers & SSO (`Keycloak`, `Authentik`, `ZITADEL`, `Ory Hydra & Kratos`), dynamic ephemeral database credential engines (`OpenBao`, `HashiCorp Vault`, `Infisical`), and Identity Governance & Administration (`MidPoint`, `OpenFGA`, `Apache Syncope`) — ideal for DBAs, IAM architects, and platform engineers building sovereign zero-trust database access stacks.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Entra ID (formerly Azure AD)](https://microsoft.com)** | Cloud identity and access management service enabling passwordless managed-identity and Entra ID token authentication for Azure SQL, PostgreSQL, MySQL, Cosmos DB, and Snowflake. | **$7 / user / month** (Entra ID P1; P2 at $10/user/mo) | **Free Forever:** $0 for basic directory, SSO & security defaults (no Conditional Access, PIM, or Identity Protection); **External ID:** first 50,000 MAUs/month free | **>$20B+ annual revenue** (Microsoft Security; Microsoft Cloud >$250B+/yr) |
| **[Okta Workforce Identity Cloud](https://okta.com)** | Enterprise Identity and Access Management (IAM) platform providing centralized SSO, adaptive MFA, SCIM provisioning, and Privileged Access governance across cloud databases and access proxies. | **$6 / user / month** (Starter tier, billed annually; $1,500/yr min) | **30-day free trial** (sandbox environment, typically capped at ~100 users for SSO/MFA evaluation) | **~$2.92B annual revenue** (FY26; ~$3.17B TTM) |
| **[Auth0 (by Okta)](https://auth0.com)** | Developer-centric authentication and authorization platform issuing short-lived OIDC/JWT tokens used to authenticate applications and users against modern database proxies. | **$35 / month** (B2C Essentials, up to 500 MAUs; B2B Essentials from $150/mo) | **Free Forever:** Up to **25,000 MAUs**, unlimited social connections, 1 custom domain, and 5 B2B organizations | **~$2.92B annual revenue** (parent Okta FY26) |
| **[MongoDB Atlas Identity and Access Management (IAM)](https://mongodb.com)** | Cloud-native database IAM uniting AWS IAM role authentication, OIDC/OAuth 2.0 workforce identity federation, X.509 certificates, and granular custom database roles. | **$0.011 / hour** (Flex tier, capped ~$30/mo; Dedicated M10 from $0.08/hr / ~$56/mo) | **Free Forever (M0):** 512 MB storage, shared RAM/vCPU, 1 free cluster per project, no automated backups | **~$2.46B annual revenue** ($2.78B TTM; ~$19B–$21B market cap) |
| **[CyberArk Privileged Access Manager](https://cyberark.com)** | Enterprise PAM and identity security platform automating database credential vaulting, session isolation, least-privilege elevation, and threat analytics for critical databases. | **~$44,000 / year** (Privilege Cloud SaaS baseline 25-user package; ~$800–$1,200/user/yr) | **30-day sales-assisted PoC** (Privilege Cloud test tenant limited to ~20 test users; no self-serve free tier) | **~$1.36B annual revenue** ($1.44B ARR; ~$20.6B market cap) |
| **[SailPoint Identity Security Cloud](https://sailpoint.com)** | AI-driven Identity Governance and Administration (IGA) platform automating database access certifications, separation-of-duties (SoD) policies, and lifecycle role provisioning. | **~$75,000 / year** (mid-market/enterprise entry; ~$30–$90+ per identity/yr) | **Sales-led demo / PoC only** (no public self-serve free trial or personal sandbox) | **~$1.22B TTM revenue** ($1.38B ARR; ~$13B valuation) |
| **[Ping Identity](https://pingidentity.com)** | Enterprise identity security platform delivering federated OAuth2/OIDC tokens, MFA, and zero-trust policy enforcement for hybrid cloud data platforms. | **$3 / user / month** (PingOne for Workforce Essential, billed annually) | **30-day free trial** (full PingOne cloud evaluation environment) | **~$800M+ ARR** ($2.8B acquisition valuation) |
| **[Saviynt Enterprise Identity Cloud](https://saviynt.com)** | Converged cloud IGA and Privileged Access Management suite governing fine-grained application and database entitlements, JIT access requests, and compliance audits. | **~$15–$25 / user / month** (est. base per-identity subscription; enterprise deployments $360K+/yr) | **Free Tier (Zuma Insights):** AI identity security insights only; **Sales-led PoC** for core EIC (no self-serve time-limited trial) | **~$300M+ ARR** (~$3B valuation) |
| **[Teleport Enterprise](https://goteleport.com)** | Identity-first infrastructure access platform issuing short-lived X.509 certificates and JWTs for PostgreSQL, MySQL, MongoDB, SQL Server, and Redis with MFA, RBAC, and per-query session recording. | **~$50,000 / year** (Enterprise minimum contract commitment, usage-based on MAUs & protected resources) | **14-day free trial** (cloud/enterprise); **Community Edition** free for small teams/hobbyists with commercial revenue/headcount & SSO limits | **~$1.1B valuation** (private, undisclosed revenue) |
| **[StrongDM](https://strongdm.com)** | Zero-trust Privileged Access Management (PAM) and infrastructure access proxy centralizing SSO/MFA authentication, just-in-time database permissions, and full SQL query recording. | **~$50 / user / month** (typically 10–20 seat minimum) | **14-day free trial** (sales-coordinated evaluation; no permanent free tier) | **~$16M–$38M est. ARR** (~$270M valuation prior to Delinea acquisition) |



## Open-Source GitHub Projects



- **[Teleport (Community Edition)](https://github.com)**  

  Leading open-source identity-aware access proxy replacing static database passwords with short-lived certificates, hardware MFA, RBAC, and complete SQL query session recordings.



- **[Keycloak](https://github.com)**  

  Industry-standard open-source Identity and Access Management (IAM) server supporting OIDC, OAuth 2.0, SAML 2.0, LDAP/Active Directory federation, and fine-grained group/role claims for database proxies.



- **[OpenBao](https://github.com)** & **[HashiCorp Vault](https://github.com)**  

  Open-source secrets management engines generating dynamic, short-lived, auto-revoking database users and passwords on demand for PostgreSQL, MySQL, MongoDB, Oracle, and MSSQL.



- **[HashiCorp Boundary](https://github.com)**  

  Open-source identity-based access management proxy providing secure, dynamic credential injection and session brokering for databases and private hosts without exposing networks or static secrets.



- **[Authentik](https://github.com)**  

  Modern, flexible open-source Identity Provider (IdP) and authentication proxy supporting OIDC, SAML, LDAP, SCIM, and conditional MFA flows for internal database portals and proxies.



- **[ZITADEL](https://github.com)**  

  Cloud-native, multi-tenant open-source identity infrastructure written in Go featuring event-sourced audit trails, OIDC/SAML, passkeys, and machine-to-machine service user authentication.



- **[Hoop.dev](https://github.com)**  

  Open-source identity-aware access gateway for databases and infrastructure offering zero-trust session auditing, AI-assisted PII data masking on query outputs, and Slack JIT approval workflows.



- **[MidPoint (Evolveum)](https://github.com)**  

  Comprehensive open-source Identity Governance and Administration (IGA) platform (open-source SailPoint/Saviynt alternative) automating user lifecycle provisioning, RBAC, and access reviews.



- **[Apache Syncope](https://github.com)**  

  Enterprise open-source system for managing digital identities, role provisioning, password synchronization, and compliance workflows across directories and databases.



- **[Ory Hydra & Ory Kratos](https://github.com)**  

  Cloud-native, high-throughput OAuth 2.0 / OpenID Connect provider and identity management suite written in Go for issuing verifiable tokens to data gateways and proxies.



- **[Infisical](https://github.com)**  

  Modern open-source secret management platform featuring dynamic database credential leasing, automatic secret rotation, and end-to-end encryption for engineering teams.



- **[OpenFGA](https://github.com)**  

  CNCF-incubating high-performance, fine-grained authorization engine inspired by Google Zanzibar for modeling complex Relationship-Based Access Control (ReBAC) over databases and tenants.



- **[Open Policy Agent (OPA)](https://github.com)**  

  CNCF-graduated policy-as-code engine (`Rego`) evaluating identity claims, time-of-day, and MFA posture to authorize database proxy connections and Trino queries.



- **[Dex (IdP Connector)](https://github.com)**  

  Lightweight open-source OpenID Connect (OIDC) identity provider that acts as a federated portal bridging GitHub, GitLab, LDAP, and SAML logins into Kubernetes and database access tools.



- **[casbin](https://github.com)** & **[Cerbos](https://github.com)**  

  Open-source authorization libraries and stateless policy decision points enforcing RBAC and ABAC rules mapped directly from IdP JWT claims.



- **[FreeIPA](https://github.com)**  

  Integrated open-source identity and authentication solution for Linux environments combining LDAP, Kerberos, DNS, and Dogtag Certificate Authority for enterprise database Kerberos auth.



- **[Kanidm](https://github.com)**  

  Modern, security-hardened open-source identity management platform written in Rust featuring native WebAuthn/passkeys, OAuth2/OIDC, and POSIX/LDAP directory integration.



### Additional Strong Open-Source Options



- **[PostgreSQL Native OIDC / PAM / LDAP & SCRAM-SHA-256 Auth](https://github.com)** for configuring database-level external directory authentication and strict `pg_hba.conf` host rules.

- **[Apache Ranger](https://github.com)** for synchronizing LDAP/Active Directory groups into centralized row-level and column-level lakehouse permissions.

- **[Permifrost](https://github.com)** for declaratively managing warehouse IAM roles, user grants, and privilege hierarchies as version-controlled YAML in Git.

- **[Pomerium](https://github.com)** for an open-source identity-aware access proxy securing internal web-based database GUIs (pgAdmin, Adminer, Superset) with SSO.

- Many community **GitHub Actions / Terraform OIDC Workload Identity** modules eliminating long-lived database passwords in CI/CD pipelines.
