# User Story

As a **registered user**  
I want to **reset my password via email**  
So that **I can regain access to my account without contacting support**

---

# Acceptance Criteria (Gherkin)

## Scenario 1: Successful password reset request
**Given** the user has a registered account with a valid email address  
**When** the user submits a password reset request  
**Then** the system sends a password reset email with a secure reset link

## Scenario 2: Password reset with invalid email
**Given** the user submits an email address that is not registered  
**When** the user requests a password reset  
**Then** the system displays a generic confirmation message without revealing account existence

## Scenario 3: Expired password reset link
**Given** the user opens a password reset link that has expired  
**When** the user attempts to set a new password  
**Then** the system rejects the request and prompts the user to request a new reset link

---

# Non-Functional Requirements (if applicable)

- Performance: Password reset email must be sent within 1 minute.
- Security: Reset links must be single-use and expire after 15 minutes.
- Usability: User receives clear instructions in the reset email.
- Reliability: Email delivery failures must be logged and retried.

---

# Assumptions

- The user has access to the email address associated with the account.
- The system already supports email notifications.
- Password complexity rules are defined elsewhere.

---

# Open Questions

1. Should password reset attempts be rate-limited per user or IP?
2. What is the required password complexity?
3. Should users be notified after a successful password change?
4. Is multi-factor authentication required for password reset?

---

# Definition of Done (DoD)

- User story reviewed and approved by stakeholders
- Acceptance criteria validated and agreed upon
- Security requirements reviewed by security team
- Error handling and edge cases implemented
- Logging and monitoring configured
- Unit and integration tests created
- Documentation updated in Confluence
