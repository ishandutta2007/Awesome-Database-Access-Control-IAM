![Awesome Database Access Control (IAM) Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Database-Access-Control-IAM/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Database-Access-Control-IAM"><img src="https://img.shields.io/badge/Updated-December%202026-blue?style=flat-square" alt="Last Updated" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🔐 Awesome Database Access Control (IAM)

> **Curated List of SaaS Platforms & Open-Source GitHub Projects for Database Identity & Access Management (IAM), Zero-Trust Database Proxies, Short-Lived X.509 Certificate Auth, Privileged Access Management (PAM), Dynamic Ephemeral Credentials & Just-in-Time (JIT) Governance.**

**Last updated: December 2026**

This repository tracks notable **enterprise SaaS platforms** and **open-source projects** for **Database Access Control (IAM)** and **Zero-Trust Infrastructure Security**. These tools federate enterprise Identity Providers (**OIDC / OAuth 2.0 / SAML 2.0 / LDAP**) directly with relational, NoSQL, and cloud data warehouse infrastructure—replacing static database passwords with **short-lived X.509 certificates**, **dynamic ephemeral credentials**, **Just-in-Time (JIT) Slack/Teams approval workflows**, **role-based & relationship-based access governance (RBAC/ReBAC)**, and **full SQL session auditing**.

Contributions are welcome! Open a Pull Request to add or update entries.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **Identity & Access Management (IAM) and Privileged Access Management (PAM)** market—which underpins zero-trust database access control—is estimated at **$22B–$26B+ in annual spend** (2026), growing at ~13–15% CAGR as enterprises replace static database credentials with ephemeral, identity-aware access. The sector is **moderately fragmented**: hyperscale incumbents (**Microsoft Entra ID, Okta, CyberArk, SailPoint**) dominate broad enterprise workforce/IGA budgets, while specialized zero-trust database proxies and developer-first platforms (**Teleport, StrongDM, Infisical, Hoop.dev**) compete aggressively on cloud-native UX, Kubernetes/DB integration, and JIT workflows rather than a single winner-take-all monopoly.

---

## ☁️ SaaS / Hosted Platforms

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

---

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[Keycloak](https://github.com/keycloak/keycloak)** [![GitHub_Stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white)](https://github.com/keycloak/keycloak/stargazers)  
  Industry-standard open-source Identity and Access Management (IAM) server supporting OIDC, OAuth 2.0, SAML 2.0, LDAP/Active Directory federation, and fine-grained group/role claims for database proxies.

- **[HashiCorp Vault](https://github.com/hashicorp/vault)** [![GitHub_Stars](https://img.shields.io/github/stars/hashicorp/vault?style=social&color=white)](https://github.com/hashicorp/vault/stargazers)  
  Secrets management engine generating dynamic, short-lived, auto-revoking database users and passwords on demand for PostgreSQL, MySQL, MongoDB, Oracle, and MSSQL.

- **[Infisical](https://github.com/Infisical/infisical)** [![GitHub_Stars](https://img.shields.io/github/stars/Infisical/infisical?style=social&color=white)](https://github.com/Infisical/infisical/stargazers)  
  Modern open-source secret management platform featuring dynamic database credential leasing, automatic secret rotation, and end-to-end encryption for engineering teams.

- **[Authelia](https://github.com/authelia/authelia)** [![GitHub_Stars](https://img.shields.io/github/stars/authelia/authelia?style=social&color=white)](https://github.com/authelia/authelia/stargazers)  
  Open-source authentication and authorization server providing 2FA/MFA, SSO, and OIDC/OAuth 2.0 reverse-proxy protection for internal database admin portals and data tools.

- **[Authentik](https://github.com/goauthentik/authentik)** [![GitHub_Stars](https://img.shields.io/github/stars/goauthentik/authentik?style=social&color=white)](https://github.com/goauthentik/authentik/stargazers)  
  Modern, flexible open-source Identity Provider (IdP) and authentication proxy supporting OIDC, SAML, LDAP, SCIM, and conditional MFA flows for internal database portals and proxies.

- **[Teleport (Community Edition)](https://github.com/gravitational/teleport)** [![GitHub_Stars](https://img.shields.io/github/stars/gravitational/teleport?style=social&color=white)](https://github.com/gravitational/teleport/stargazers)  
  Leading open-source identity-aware access proxy replacing static database passwords with short-lived certificates, hardware MFA, RBAC, and complete SQL query session recordings.

- **[Casbin](https://github.com/casbin/casbin)** [![GitHub_Stars](https://img.shields.io/github/stars/casbin/casbin?style=social&color=white)](https://github.com/casbin/casbin/stargazers)  
  Open-source authorization library supporting ACL, RBAC, and ABAC access control models mapped directly from IdP JWT claims across microservices and data layers.

- **[Ory Hydra](https://github.com/ory/hydra)** [![GitHub_Stars](https://img.shields.io/github/stars/ory/hydra?style=social&color=white)](https://github.com/ory/hydra/stargazers)  
  Cloud-native, high-throughput OAuth 2.0 and OpenID Connect provider written in Go for issuing verifiable tokens to data gateways and database proxies.

- **[ZITADEL](https://github.com/zitadel/zitadel)** [![GitHub_Stars](https://img.shields.io/github/stars/zitadel/zitadel?style=social&color=white)](https://github.com/zitadel/zitadel/stargazers)  
  Cloud-native, multi-tenant open-source identity infrastructure written in Go featuring event-sourced audit trails, OIDC/SAML, passkeys, and machine-to-machine service user authentication.

- **[Casdoor](https://github.com/casdoor/casdoor)** [![GitHub_Stars](https://img.shields.io/github/stars/casdoor/casdoor?style=social&color=white)](https://github.com/casdoor/casdoor/stargazers)  
  UI-first open-source Identity and Access Management (IAM) / Single Sign-On (SSO) platform supporting OAuth 2.0, OIDC, SAML, CAS, LDAP, and WebAuthn.

- **[Logto](https://github.com/logto-io/logto)** [![GitHub_Stars](https://img.shields.io/github/stars/logto-io/logto?style=social&color=white)](https://github.com/logto-io/logto/stargazers)  
  Open-source auth infrastructure for modern apps and APIs offering OIDC/OAuth 2.0, RBAC, multi-tenancy, and machine-to-machine tokens for data services.

- **[Ory Kratos](https://github.com/ory/kratos)** [![GitHub_Stars](https://img.shields.io/github/stars/ory/kratos?style=social&color=white)](https://github.com/ory/kratos/stargazers)  
  Cloud-native identity and user management system written in Go handling registration, MFA, passkeys, and profile schemas for zero-trust gateways.

- **[Open Policy Agent (OPA)](https://github.com/open-policy-agent/opa)** [![GitHub_Stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers)  
  CNCF-graduated policy-as-code engine (`Rego`) evaluating identity claims, time-of-day, and MFA posture to authorize database proxy connections and Trino queries.

- **[Dex (IdP Connector)](https://github.com/dexidp/dex)** [![GitHub_Stars](https://img.shields.io/github/stars/dexidp/dex?style=social&color=white)](https://github.com/dexidp/dex/stargazers)  
  Lightweight open-source OpenID Connect (OIDC) identity provider that acts as a federated portal bridging GitHub, GitLab, LDAP, and SAML logins into Kubernetes and database access tools.

- **[OpenBao](https://github.com/openbao/openbao)** [![GitHub_Stars](https://img.shields.io/github/stars/openbao/openbao?style=social&color=white)](https://github.com/openbao/openbao/stargazers)  
  Open-source community-driven fork of Vault generating dynamic, short-lived, auto-revoking database users and passwords on demand for PostgreSQL, MySQL, MongoDB, and MSSQL.

- **[OpenFGA](https://github.com/openfga/openfga)** [![GitHub_Stars](https://img.shields.io/github/stars/openfga/openfga?style=social&color=white)](https://github.com/openfga/openfga/stargazers)  
  CNCF-incubating high-performance, fine-grained authorization engine inspired by Google Zanzibar for modeling complex Relationship-Based Access Control (ReBAC) over databases and tenants.

- **[Kanidm](https://github.com/kanidm/kanidm)** [![GitHub_Stars](https://img.shields.io/github/stars/kanidm/kanidm?style=social&color=white)](https://github.com/kanidm/kanidm/stargazers)  
  Modern, security-hardened open-source identity management platform written in Rust featuring native WebAuthn/passkeys, OAuth2/OIDC, and POSIX/LDAP directory integration.

- **[Pomerium](https://github.com/pomerium/pomerium)** [![GitHub_Stars](https://img.shields.io/github/stars/pomerium/pomerium?style=social&color=white)](https://github.com/pomerium/pomerium/stargazers)  
  Open-source identity-aware access proxy securing internal web-based database GUIs (pgAdmin, Adminer, Superset) and TCP services with SSO.

- **[Cerbos](https://github.com/cerbos/cerbos)** [![GitHub_Stars](https://img.shields.io/github/stars/cerbos/cerbos?style=social&color=white)](https://github.com/cerbos/cerbos/stargazers)  
  Stateless open-source policy decision point (PDP) enforcing context-aware RBAC and ABAC rules mapped directly from IdP JWT claims.

- **[HashiCorp Boundary](https://github.com/hashicorp/boundary)** [![GitHub_Stars](https://img.shields.io/github/stars/hashicorp/boundary?style=social&color=white)](https://github.com/hashicorp/boundary/stargazers)  
  Open-source identity-based access management proxy providing secure, dynamic credential injection and session brokering for databases and private hosts without exposing networks or static secrets.

- **[SPIRE (SPIFFE Runtime Environment)](https://github.com/spiffe/spire)** [![GitHub_Stars](https://img.shields.io/github/stars/spiffe/spire?style=social&color=white)](https://github.com/spiffe/spire/stargazers)  
  CNCF-graduated workload identity platform issuing short-lived X.509 SVIDs and JWTs for zero-trust service-to-database mTLS authentication.

- **[FreeIPA](https://github.com/freeipa/freeipa)** [![GitHub_Stars](https://img.shields.io/github/stars/freeipa/freeipa?style=social&color=white)](https://github.com/freeipa/freeipa/stargazers)  
  Integrated open-source identity and authentication solution for Linux environments combining LDAP, Kerberos, DNS, and Dogtag Certificate Authority for enterprise database Kerberos auth.

- **[Apache Ranger](https://github.com/apache/ranger)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/ranger?style=social&color=white)](https://github.com/apache/ranger/stargazers)  
  Centralized security framework synchronizing LDAP/Active Directory groups into fine-grained row-level and column-level lakehouse permissions.

- **[Hoop.dev](https://github.com/hoophq/hoop)** [![GitHub_Stars](https://img.shields.io/github/stars/hoophq/hoop?style=social&color=white)](https://github.com/hoophq/hoop/stargazers)  
  Open-source identity-aware access gateway for databases and infrastructure offering zero-trust session auditing, AI-assisted PII data masking on query outputs, and Slack JIT approval workflows.

- **[MidPoint (Evolveum)](https://github.com/Evolveum/midpoint)** [![GitHub_Stars](https://img.shields.io/github/stars/Evolveum/midpoint?style=social&color=white)](https://github.com/Evolveum/midpoint/stargazers)  
  Comprehensive open-source Identity Governance and Administration (IGA) platform (open-source SailPoint/Saviynt alternative) automating user lifecycle provisioning, RBAC, and access reviews.

- **[Apache Syncope](https://github.com/apache/syncope)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/syncope?style=social&color=white)](https://github.com/apache/syncope/stargazers)  
  Enterprise open-source system for managing digital identities, role provisioning, password synchronization, and compliance workflows across directories and databases.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Database-Access-Control-IAM&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Database-Access-Control-IAM&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Database Access Control (IAM)**! 🙏  
If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** and contribute new tools or updates via Pull Requests
- 📢 **Share** it with your security, DBA, and platform engineering teams

☕ **Buy me a coffee / Sponsor my work:** [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)
