[⬅️ Back to Main Guide](../README.md) | [📋 Developer Index](./19_index.md)

# GDPR & Privacy Compliance Checklist

> **Target Audience**: Backend, Frontend, and Product Managers  
> **Objective**: Ensure adherence to privacy principles and data protection laws (GDPR and local laws)

---

## 1. Core Privacy Principles

- **Privacy by Design**: Privacy is built into the system architecture (not as an afterthought patch).
- **Data Minimization**: Only data necessary to provide the service is collected.
- **Purpose Limitation**: Data is used strictly for the purpose communicated to the user.

---

## 2. User Rights Implementation

The system must provide the following capabilities via API and UI:

### 2.1. Right to Access
- [ ] **Data Export**: "Download My Data" button in the user profile.
- [ ] Export must be in a machine-readable format (JSON) including: profile info, addresses, order history, logins.

### 2.2. Right to be Forgotten
- [ ] "Delete Account" button in security settings.
- [ ] Immediate execution of Soft Delete process (preventing login).
- [ ] Execution of Anonymization process after the legal grace period (Refer to `17_data_retention_policy.md`).

### 2.3. Right to Rectification
- [ ] User can edit all their identity information and addresses.
- [ ] If re-authentication is needed (e.g., changing mobile number), the OTP process must be completed.

### 2.4. Right to Restrict Processing
- [ ] Profile settings: "Opt-out of behavioral analysis (AI tracking)".
- [ ] Profile settings: "Opt-out of promotional messages".

---

## 3. Consent Management

- [ ] **Cookie Consent**: Cookie banner categorizing cookies (essential, analytical, marketing).
- [ ] **Marketing Consent**: **Opt-in** checkboxes (not pre-checked) on registration and checkout forms for newsletters or promo SMS.
- [ ] **TOS & Privacy Policy**: Links to terms and policies on all data collection forms.
- [ ] **Consent Logging**: Log the time and IP of the user who agreed to the terms (Consent Log).

---

## 4. Data Protection (Security)

- [ ] **Encryption in Transit**: Use HTTPS for all communications.
- [ ] **Encryption at Rest**: Database encryption at the disk level.
- [ ] **Data Masking**: Mask sensitive information in logs (e.g., card numbers, passwords).
- [ ] **Access Control**: Access to users' personal data in the Admin Panel must be restricted to specific roles (RBAC).

---

## 5. Third-party Processors

Any external service receiving user data must be listed and reviewed:
- Payment Gateways (Order number, amount, phone number)
- SMS Providers (Phone number, name)
- Email Services (Email, name, order content)
- Postal Services (Address, name, phone)
- *A Non-Disclosure Agreement (NDA) must be established with these services.*

---

## 6. Data Breach Protocol

In the event a data breach is detected:
1. Lock down suspicious access.
2. Notify affected users within 72 hours.
3. Force password resets (if credentials were breached).
4. Record a full report in the security logs.
