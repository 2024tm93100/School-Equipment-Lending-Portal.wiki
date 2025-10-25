Security & Login Process

1. Overview of Authentication
The School Equipment Lending Portal uses a modern, industry-standard authentication protocol to ensure the security of all student, staff, and equipment data.

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/a1c6aff2-b9e2-483e-a838-99aa9b89d624" />

2. Login Process Flow (Recommended: OpenID Connect)

The portal has been configured to use OpenID Connect (OIDC), a secure and standard layer built on OAuth 2.0. This approach outsources the core identity verification to a dedicated, trusted identity system (like the school's existing Active Directory, Google Workspace, or an internal Identity Provider like Keycloak).

High-Level Steps:

User Access: A user navigates to the portal and clicks the "Login" button.
Redirection to IdP: The portal immediately redirects the user's browser to the school's dedicated Identity Provider (IdP).
Authentication: The user enters their official School Credentials (e.g., student ID and password) on the secure IdP page.
Token Issuance: Upon successful login, the IdP sends a signed ID Token (JWT) containing the user's identity and their assigned Roles (Student, Staff, or Admin) back to the portal.
Access Granted: The portal validates the token and establishes a secure session for the user, granting them access to the features corresponding to their role.

3. Advanced Authentication Rationale: Why OIDC is Preferred

While the portal initially supported simple username/password and basic self-managed JWT, OpenID Connect (OIDC) is the preferred and implemented method for security, usability, and future-proofing.

<img width="628" height="688" alt="image" src="https://github.com/user-attachments/assets/c7d94c4c-1980-4f31-a93e-3c08e8be4aae" />

**# **Alternative Consideration: SAML 2.0

SAML is a strong protocol for enterprise SSO, but it is typically heavier and more complex to implement in modern, RESTful applications. OIDC provides the same SSO benefits with a simpler, JSON/REST-based structure that aligns perfectly with the Spring Boot framework.
