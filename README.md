# Enterprise SSO & Identity Federation

## Project Overview

This project simulates an enterprise identity environment using Microsoft Entra ID to configure secure application authentication, authorization, and single sign-on (SSO).

## Objectives

- Configure SAML 2.0 single sign-on.
- Configure enterprise applications and user assignments.
- Implement OAuth 2.0 authorization and API permissions.
- Configure OpenID Connect (OIDC) authentication.
- Analyze SAML assertions and JSON Web Tokens (JWTs).
- Test and troubleshoot application access.

## Technologies Used

- Microsoft Entra ID
- SAML 2.0
- OAuth 2.0
- OpenID Connect (OIDC)
- Microsoft Graph API
- GitHub

## Phase 2: Enterprise Application Integration

Added the Microsoft Entra SAML Toolkit application to Microsoft Entra ID to simulate enterprise application integration and configure SAML-based single sign-on (SSO).
<img width="1917" height="865" alt="image" src="https://github.com/user-attachments/assets/a4c1b6a0-f48d-473d-83ae-c8b7acb7897f" />

### Application Access Restrictions

Configured the enterprise application to require user assignment, ensuring that only explicitly assigned users can access the application. This supports the principle of least privilege.
<img width="1917" height="867" alt="image" src="https://github.com/user-attachments/assets/216e5a4c-bc3e-4d2b-8b18-05ceebb27f53" />

### Application User Assignment

Assigned Brian Luke to the Microsoft Entra SAML Toolkit application to simulate enterprise access provisioning and enforce application access restrictions.
<img width="1917" height="857" alt="image" src="https://github.com/user-attachments/assets/b731afc8-db31-4792-a647-6bdbcce684a8" />

### SAML Service Provider Configuration

Configured the SAML Toolkit using Microsoft Entra ID's identity provider information and SAML signing certificate. The application generated service provider-specific sign-on and assertion consumer service (ACS) URLs for the SSO integration.
<img width="1915" height="820" alt="image" src="https://github.com/user-attachments/assets/d9f31f3f-0fc2-4571-bd68-8711ce38c626" />

### Basic SAML Configuration

Configured the Entity ID, Assertion Consumer Service (ACS) URL, and Sign-on URL in Microsoft Entra ID using the service provider's configuration information. These settings establish the application identity and define the endpoints used for SAML authentication.
<img width="1915" height="861" alt="image" src="https://github.com/user-attachments/assets/d38ff5b8-de23-4616-9c72-350b1f234d2b" />










## Project Status

In Progress
