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
- Postman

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

Configured the Entity ID, Reply URL, and Sign-on URL in Microsoft Entra ID using the information provided by the SAML Toolkit. This allows Entra ID to identify the application and know where to send the authentication response after a user signs in.
<img width="1915" height="861" alt="image" src="https://github.com/user-attachments/assets/d38ff5b8-de23-4616-9c72-350b1f234d2b" />

### SAML Attributes and Claims

Verified that the Name ID uses the email address format and is mapped to the user's UPN in Microsoft Entra ID. This allows the application to identify the user and match their Entra ID identity to their application account during SAML authentication.
<img width="1911" height="860" alt="image" src="https://github.com/user-attachments/assets/89f3a756-3148-4db5-b493-6287c17da848" />

## Phase 3: SAML Authentication and Access Testing

### Successful SAML Authentication

Tested SAML single sign-on using Brian Luke's Microsoft Entra ID credentials. Brian successfully signed into the SAML Toolkit without using his separate application password, confirming that the SAML integration worked.
<img width="1917" height="861" alt="sc77" src="https://github.com/user-attachments/assets/1b25d98b-ddbd-4dcf-a5c6-edf628e1e98a" />
<img width="1917" height="866" alt="image" src="https://github.com/user-attachments/assets/60065cac-bdf3-407e-84ac-9486109c62ad" />

### Sign-in Log Verification

Reviewed the sign-in logs in Microsoft Entra ID to confirm that Brian Luke successfully authenticated to the SAML Toolkit. The logs showed successful sign-in attempts with no authentication errors on those attempts.
<img width="1917" height="812" alt="image" src="https://github.com/user-attachments/assets/d1e1f6fe-9c81-45bf-a700-fd650961ca76" />

### Unauthorized Access Testing

Tested SAML single sign-on using Carol Living's Entra ID account without assigning her to the application. Entra ID denied access with error code AADSTS50105, confirming that users who are not assigned to the application cannot access it through SSO.
<img width="1917" height="861" alt="image" src="https://github.com/user-attachments/assets/b19201dc-2af9-4e8e-8af7-fa5a4fcfd146" />

### Failed Sign-in Log Verification

Reviewed Carol Living's sign-in logs in Microsoft Entra ID and confirmed that her sign-in failed with error code 50105 because she was not assigned to the application. This verified that the application access restrictions were working as expected.
<img width="1910" height="856" alt="image" src="https://github.com/user-attachments/assets/6abbd6c7-23d3-4b49-bd0f-ef56fc3f7bf7" />

## Phase 4: OAuth 2.0 Authorization

### Application Registration

Registered an application named OAuth-Graph-Lab in Microsoft Entra ID to test OAuth 2.0 authorization and API access using Microsoft Graph and Postman. Configured the application as single-tenant to restrict access to users within the organization's directory.
<img width="1912" height="861" alt="image" src="https://github.com/user-attachments/assets/3b9714af-92df-426d-92aa-e6c48fc729b2" />

### API Permissions

Verified the Microsoft Graph User.Read delegated permission for the registered application. This permission allows the application to read the signed-in user's profile without requesting access to other users' information, following the principle of least privilege.
<img width="1915" height="857" alt="image" src="https://github.com/user-attachments/assets/6565d6f3-6021-4a7f-be8d-5ba438e1ed4e" />

### Redirect URI Configuration

Configured the Postman Redirect URI in Microsoft Entra ID to ensure that users are redirected back to Postman after signing in and authorizing access. This allows Postman to receive the authorization code needed to request an OAuth 2.0 access token.
<img width="1911" height="857" alt="image" src="https://github.com/user-attachments/assets/ec807384-0319-47a3-b68f-012835ed9571" />

### API Access Without an Access Token

Attempted to retrieve user profile information from Microsoft Graph using Postman without providing an access token. The API returned a 401 Unauthorized response, confirming that a valid access token is required to access the resource.
<img width="1572" height="965" alt="image" src="https://github.com/user-attachments/assets/adfcd4e4-a678-4f9e-adc8-a6ae53e08870" />

### Successful OAuth 2.0 API Request

Used Postman to obtain an OAuth 2.0 access token from Microsoft Entra ID and retrieve Kelly White's profile through Microsoft Graph using the delegated User.Read permission. The request returned a 200 OK response, confirming successful API access.
<img width="1582" height="987" alt="image" src="https://github.com/user-attachments/assets/84b18d93-1f71-4bfb-be37-8a7a40493978" />

### Unauthorized API Access Testing

Attempted to retrieve all Entra ID users through Microsoft Graph using the same access token. The request returned a 403 Forbidden response because the application only had User.Read permission, demonstrating least privilege and proper enforcement of API permissions.
<img width="1582" height="987" alt="image" src="https://github.com/user-attachments/assets/d4ecfe0c-752a-4998-ba0e-0327af52b6ab" />

## Phase 6: OpenID Connect (OIDC)

Configured OpenID Connect scopes in Postman to obtain an ID token from Microsoft Entra ID. Decoded and inspected the token to review Kelly White's identity information, token issuer, audience, and expiration time.

This demonstrated how OIDC provides user identity information to applications through ID tokens.
<img width="1050" height="701" alt="image" src="https://github.com/user-attachments/assets/cc29ee35-44c2-4797-97a3-6aa1822623fb" />

## Conclusion

Successfully configured SAML 2.0, OAuth 2.0, and OpenID Connect (OIDC) using Microsoft Entra ID, Microsoft Graph, and Postman.

Tested authorized and unauthorized application access, reviewed sign-in logs, enforced API permissions, and inspected ID token claims.

This project strengthened my understanding of enterprise application integration, identity federation, single sign-on, authentication, authorization, and the principle of least privilege.
