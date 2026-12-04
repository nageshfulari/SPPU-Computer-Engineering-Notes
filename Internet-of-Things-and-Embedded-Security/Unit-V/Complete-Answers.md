# Unit V – Identity and Access Management Solutions for IoT
## Complete SPPU Exam Answers | Internet of Things and Embedded Security (410401)

These answers cover the supplied Unit V syllabus and the five previous-year papers reviewed for this subject. The answers use simple academic English, mark-appropriate detail and hand-drawable diagrams.

---

## Q1. Explain a Holistic Identity and Access Management (IAM) Program for IoT. [8–9 Marks]

### 1. Introduction
Identity and Access Management (IAM) is a framework of policies, processes and technologies used to identify users and devices, verify their identities and control their access to resources.

In an IoT environment, IAM manages identities of people, sensors, gateways, applications and other connected devices throughout their lifecycle. A holistic IAM program combines identity management, authentication, authorization, credential management, monitoring and access control.

### 2. Main Components of an IoT IAM Program

1. **Identity registration and provisioning:** Each user or device is registered and assigned a unique identity. Required attributes such as device type, owner and role are associated with it.
2. **Authentication:** Verifies the identity of an entity using passwords, cryptographic keys, certificates or other suitable credentials.
3. **Authorization:** Determines which resources and operations an authenticated entity is permitted to access.
4. **Credential management:** Securely generates, distributes, stores, updates, renews and revokes credentials.
5. **Access control:** Enforces permissions using policies and models such as RBAC and ABAC.
6. **Identity lifecycle management:** Handles identity creation, activation, updates, suspension, deactivation and deletion.
7. **Monitoring and auditing:** Records authentication attempts, account activity and access events to detect misuse.
8. **IAM infrastructure:** Uses mechanisms such as Public Key Infrastructure (PKI), digital certificates and IEEE 802.1X to support secure identity verification and network access.

### 3. Working of IAM in IoT

```text
        User / IoT Device
                |
                v
       Identity Registration
                |
                v
       Credential Provisioning
                |
                v
          Authentication
                |
                v
          Authorization
                |
                v
          Access Control
                |
         +------+------+
         |             |
       Allow          Deny
         |
         v
    IoT Resources
         |
         v
 Monitoring, Auditing
 and Lifecycle Updates
```

**Steps:**
1. A user or IoT device is registered with the IAM system.
2. A unique identity and suitable credentials are provisioned.
3. The entity requests access to an IoT service or resource.
4. The authentication mechanism verifies the submitted credentials.
5. The authorization mechanism checks roles, attributes and policies.
6. The access-control system grants or denies the requested operation.
7. Activities are monitored and identities are updated or revoked when necessary.

### 4. Importance of IAM in IoT
- Prevents unauthorized access to devices and services.
- Helps distinguish genuine devices from unknown or malicious devices.
- Protects sensitive data and connected infrastructure.
- Supports centralized policy enforcement and auditing.
- Enables secure onboarding and removal of IoT devices.
- Reduces risks caused by default, shared or compromised credentials.

### 5. Conclusion
A holistic IAM program provides end-to-end identity and access control for users and devices. It is essential for securing large IoT environments because it ensures that only verified and authorized entities can access resources.

---

## Q2. Explain Identity Management and Access Management in IoT. [8–9 Marks]

### 1. Introduction
Identity Management and Access Management are related parts of IAM, but they perform different functions.

- **Identity Management:** Deals with creating, maintaining and managing the digital identities of users and IoT devices.
- **Access Management:** Deals with deciding and enforcing what an authenticated identity is allowed to access.

### 2. Identity Management

Identity Management manages the complete identity lifecycle of a user or device.

**Main activities:**
1. **Identity creation:** Creates a digital identity for a new user or device.
2. **Registration:** Records identity details in the identity repository.
3. **Credential provisioning:** Assigns credentials such as passwords, keys or certificates.
4. **Attribute management:** Maintains information such as role, device type, owner and department.
5. **Identity updates:** Updates identity details when the entity or its status changes.
6. **Suspension and deactivation:** Temporarily suspends or disables identities when required.
7. **Deletion:** Removes identities when they are no longer needed, according to retention and security policies.

### 3. Access Management

Access Management controls the resources and operations available to an authenticated identity.

**Main activities:**
1. **Authentication check:** Uses the authentication result to establish the identity of the requester.
2. **Permission assignment:** Associates users or devices with suitable permissions.
3. **Authorization:** Evaluates whether the requested action is allowed.
4. **Policy enforcement:** Enforces access decisions at the relevant resource or service.
5. **Access review:** Checks whether permissions remain appropriate.
6. **Revocation:** Removes access when permissions are no longer valid.
7. **Monitoring and auditing:** Records access activity for security review.

### 4. Working Relationship

```text
     User / IoT Device
             |
             v
      Identity Management
   (Create, Register, Update)
             |
             v
       Authentication
             |
             v
       Access Management
   (Authorize and Enforce)
             |
       +-----+-----+
       |           |
     Allow        Deny
       |
       v
    IoT Resource
```

### 5. Difference Between Identity Management and Access Management

| Identity Management | Access Management |
|---|---|
| Manages digital identities. | Manages access to resources. |
| Focuses on who the entity is. | Focuses on what the entity can do. |
| Includes creation, registration and updates. | Includes authorization and permission enforcement. |
| Manages credentials and identity attributes. | Evaluates roles, attributes and access policies. |
| Handles identity lifecycle events. | Handles access grants, reviews and revocation. |
| Example: Registering a new temperature sensor. | Example: Allowing that sensor to publish data only to an approved broker. |

### 6. Conclusion
Identity Management establishes and maintains the identity of users and devices, whereas Access Management controls their permissions. Both are necessary for secure and reliable IoT systems.

---

## Q3. Explain IEEE 1609.2 Standard and Its Security Services. [8 Marks]

### 1. Introduction
IEEE 1609.2 is a security standard used in Wireless Access in Vehicular Environments (WAVE). It defines security services and message formats for secure communication in vehicular networks and Intelligent Transportation Systems (ITS).

It supports secure Vehicle-to-Vehicle (V2V) and Vehicle-to-Infrastructure (V2I) communication.

### 2. Security Services Provided by IEEE 1609.2

1. **Authentication:** Helps a receiver verify the origin of a received message.
2. **Integrity:** Digital signatures allow the receiver to detect whether a signed message has been modified.
3. **Digital signatures:** Messages can be signed using the sender's private signing key and verified using the corresponding public key and certificate information.
4. **Certificate-based trust:** Certificates carry public-key and identity-related information used to establish trust.
5. **Confidentiality:** Encryption mechanisms can protect message contents where confidentiality is required and supported by the communication use case.
6. **Privacy support:** Pseudonym certificates can help reduce the direct exposure of a vehicle's long-term identity during routine communication.
7. **Message validity information:** Security data can include generation and validity information to help receivers assess whether a message is current and acceptable.

### 3. Working of Secure Message Communication

```text
       Sending Vehicle
             |
       Create Message
             |
       Sign Message
       with Private Key
             |
       Attach Certificate
             |
             v
       Transmit Message
             |
             v
      Receiving Vehicle
             |
      Validate Certificate
             |
      Verify Signature
             |
      Check Message Validity
             |
       Accept / Reject
```

**Steps:**
1. The sending vehicle creates a safety or communication message.
2. It generates a digital signature using its private signing key.
3. The required certificate and security information are included with the secured message.
4. The message is transmitted to another vehicle or roadside unit.
5. The receiver validates the certificate and verifies the digital signature.
6. The receiver checks relevant validity information and security requirements.
7. If verification succeeds, the message may be processed; otherwise, it is rejected.

### 4. Applications
- Vehicle-to-Vehicle communication.
- Vehicle-to-Infrastructure communication.
- Cooperative Intelligent Transportation Systems.
- Connected vehicle safety applications.
- Secure exchange of traffic and road-condition information.

### 5. Advantages
- Supports message authentication and integrity.
- Establishes certificate-based trust.
- Helps protect vehicular communication from message tampering.
- Supports privacy mechanisms such as pseudonym certificates.
- Provides a standardized security framework for WAVE communication.

### 6. Conclusion
IEEE 1609.2 provides security services for vehicular communication by using secured message formats, digital signatures and certificates. It helps improve trust and security in connected vehicle systems.

---

## Q4. Explain Authorization and Access Control in IoT. [9 Marks]

### 1. Introduction
Authorization is the process of deciding whether an authenticated user or device is permitted to perform a particular operation on a resource. Access Control is the mechanism that enforces the authorization decision.

In IoT, these mechanisms ensure that users and devices access only the data, services and operations permitted by security policies.

### 2. Authorization
Authorization answers the question: **What is this authenticated entity allowed to do?**

Main activities:
1. Identify the requested resource and operation.
2. Obtain relevant user or device roles and attributes.
3. Evaluate the applicable security policy.
4. Decide whether to permit or deny the request.
5. Record the decision where auditing is required.

### 3. Access Control
Access Control enforces the authorization decision and prevents unauthorized use of resources.

Main activities:
1. Define access permissions for users and devices.
2. Apply access-control rules at gateways, applications or services.
3. Permit approved operations and block unauthorized operations.
4. Review and update permissions.
5. Monitor access activity and maintain audit records.

### 4. Access Control Models

1. **Discretionary Access Control (DAC):** The resource owner decides who can access the resource and what permissions are granted.
2. **Mandatory Access Control (MAC):** Access is controlled using centrally defined security policies and classifications.
3. **Role-Based Access Control (RBAC):** Permissions are assigned to roles, and users or devices receive permissions through their assigned roles.
4. **Attribute-Based Access Control (ABAC):** Access decisions are based on attributes of the subject, resource, action and environment.

### 5. Working of Authorization and Access Control

```text
     User / IoT Device
             |
             v
       Authentication
             |
             v
      Access Request
             |
             v
    Authorization Engine
             |
      Policy Evaluation
             |
             v
     Access Control Point
             |
       +-----+-----+
       |           |
     Permit       Deny
       |
       v
   Protected Resource
```

**Steps:**
1. The user or device authenticates itself.
2. It requests an operation on a resource.
3. The authorization engine collects relevant roles, attributes and policy information.
4. The policy is evaluated to determine whether the operation is permitted.
5. The access-control mechanism enforces the decision.
6. The request is allowed or denied.
7. The event may be recorded for monitoring and auditing.

### 6. Importance in IoT
- Prevents unauthorized control of connected devices.
- Protects sensitive sensor data.
- Enforces least-privilege access.
- Supports separation of duties among users and devices.
- Helps reduce the impact of compromised accounts or devices.

### 7. Conclusion
Authorization decides which operations are permitted, while Access Control enforces those decisions. Together, they protect IoT resources from unauthorized access and misuse.

---

## Q5. Explain Naming Conventions and Uniqueness Requirements for IoT Identities. [9 Marks]

### 1. Introduction
Every user and IoT device requires an identity so that it can be distinguished, authenticated and managed. A naming convention defines how identifiers are structured and assigned, while uniqueness ensures that an identifier does not incorrectly refer to multiple entities within its intended scope.

### 2. Naming Conventions
A naming convention is a set of rules used to create consistent and meaningful identifiers.

**Characteristics of a good naming convention:**
1. **Consistency:** Identifiers should follow a common format.
2. **Meaningfulness:** Where appropriate, names may include useful information such as device type or location.
3. **Simplicity:** Names should be easy to read and manage.
4. **Scalability:** The format should support a growing number of devices.
5. **Uniqueness:** Each entity should have a distinct identifier within the required scope.
6. **Stability:** An identifier should not change unnecessarily during the entity's lifetime.
7. **Manageability:** Identifiers should support registration, searching, monitoring and maintenance.

### 3. Uniqueness Requirements
1. **No duplicate identity:** Two active entities in the same identity namespace should not unintentionally share an identifier.
2. **Defined scope:** The system must specify whether uniqueness is local, organizational or global.
3. **Persistent identity:** Device identity should remain stable where long-term tracking and management require it.
4. **Collision avoidance:** Identifier-generation methods should minimize the possibility of duplicates.
5. **Secure association:** The identity should be securely associated with the actual device or user.
6. **Lifecycle handling:** Decommissioned identifiers should be handled according to reuse and audit policies.

### 4. Common Identification Methods
- **MAC address:** A link-layer address used to identify a network interface. It is not always a permanent or globally reliable device identity because addresses can be changed, randomized or duplicated.
- **IP address:** Identifies a network interface or endpoint in an IP network; it may change and should not be treated as a permanent device identity.
- **UUID:** A Universally Unique Identifier designed to make accidental collisions extremely unlikely.
- **RFID identifier:** Used to identify tagged objects in RFID systems.
- **Digital certificate:** Binds a public key to identity-related information and supports authentication. A certificate is a credential/binding, not merely a naming convention.

### 5. Example of a Structured IoT Naming Convention

```text
Organization - Location - DeviceType - DeviceNumber

Example:
ABC - PUNE - TEMP - 001
ABC - PUNE - TEMP - 002
ABC - MUM - HUM  - 001
```

This is an illustrative organizational naming format. A real deployment must define namespaces and allocation rules to prevent collisions.

### 6. Importance
- Helps identify and track devices accurately.
- Simplifies device registration and maintenance.
- Supports authentication and access-control processes.
- Reduces confusion caused by duplicate names.
- Helps manage large IoT deployments.
- Improves asset inventory and security auditing.

### 7. Conclusion
Well-defined naming conventions and uniqueness requirements are essential for reliable IoT identity management. They help ensure that each user or device can be consistently identified, authenticated and managed.

---

## Q6. Explain Account Monitoring and Control in IoT. [8 Marks]

### 1. Introduction
Account Monitoring and Control is the process of observing account activities and managing account status and permissions throughout the identity lifecycle. In IoT, it applies to user accounts, service accounts and device identities.

It helps detect suspicious activity and ensures that unused or compromised accounts cannot continue accessing resources.

### 2. Account Monitoring
Account monitoring continuously or periodically reviews account-related events.

**Important monitoring activities:**
1. **Login monitoring:** Records successful and failed login attempts.
2. **Activity monitoring:** Tracks important actions performed by users and devices.
3. **Access monitoring:** Records which resources are accessed and which operations are performed.
4. **Anomaly detection:** Identifies unusual activity, such as repeated failed logins or unexpected access patterns.
5. **Audit logging:** Maintains records of account changes, permission changes and security events.
6. **Alert generation:** Notifies administrators about suspicious or policy-violating activity.

### 3. Account Control
Account control manages the account and its permissions.

1. **Account creation:** Creates accounts for new users, devices or services.
2. **Permission assignment:** Grants only the permissions required for assigned responsibilities.
3. **Account updates:** Changes account details, roles and attributes when required.
4. **Suspension:** Temporarily disables an account, for example during investigation of suspicious activity.
5. **Deactivation:** Disables an account when it is no longer required.
6. **Deletion:** Removes an account according to organizational retention and audit policies.
7. **Credential revocation or rotation:** Replaces or invalidates compromised or outdated credentials.

### 4. Account Monitoring and Control Process

```text
       Account Creation
              |
              v
       Assign Permissions
              |
              v
       Monitor Account Use
              |
       Detect Suspicious
           Activity
              |
              v
      Review / Take Action
              |
     +--------+---------+
     |        |         |
    Update  Suspend  Deactivate
                       |
                       v
                     Delete
                 (When permitted)
```

### 5. Importance in IoT
- Detects compromised user or device accounts.
- Prevents unauthorized access through unused accounts.
- Helps maintain least-privilege permissions.
- Supports incident investigation through audit logs.
- Ensures accounts are updated when users or devices change roles or status.

### 6. Conclusion
Account Monitoring and Control provides continuous oversight of IoT identities and their permissions. It helps detect misuse, maintain correct access rights and securely remove accounts that are no longer needed.

---

## Q7. Explain Attribute-Based Access Control (ABAC) Mechanism in IoT. [9 Marks]

### 1. Introduction
Attribute-Based Access Control (ABAC) is an access-control model in which access decisions are made by evaluating attributes of the subject, resource, requested action and environment against defined policies.

It is suitable for IoT because access requirements may depend on device type, user role, resource sensitivity, location and time.

### 2. Main Attributes Used in ABAC

1. **Subject attributes:** Describe the user or device requesting access, such as identity, role, department or device type.
2. **Resource attributes:** Describe the requested resource, such as resource type, owner or sensitivity level.
3. **Action attributes:** Describe the requested operation, such as read, write, update or delete.
4. **Environment attributes:** Describe contextual conditions, such as time, location, network status or risk level.

### 3. Components of ABAC Architecture

1. **Policy Enforcement Point (PEP):** Intercepts access requests and enforces the final permit or deny decision.
2. **Policy Decision Point (PDP):** Evaluates applicable policies and makes the access decision.
3. **Policy Information Point (PIP):** Supplies attribute information required for policy evaluation.
4. **Policy Administration Point (PAP):** Creates, manages and updates access-control policies.

### 4. Working of ABAC

```text
       User / IoT Device
               |
        Access Request
               |
               v
     Policy Enforcement Point
               |
               v
     Policy Decision Point
          /         \
         v           v
   Policy Rules   Attribute Data
      (PAP)          (PIP)
          \         /
           v       v
        Evaluate Policy
               |
        Permit / Deny
               |
               v
     Policy Enforcement Point
               |
               v
        IoT Resource
```

**Steps:**
1. A user or device sends a request to access an IoT resource.
2. The PEP intercepts the request and forwards the required information for evaluation.
3. The PDP obtains subject, resource, action and environment attributes, using the PIP where required.
4. The PDP evaluates the attributes against policies managed through the PAP.
5. The PDP returns a permit or deny decision.
6. The PEP enforces the decision by allowing or blocking the request.
7. The event can be logged for auditing.

### 5. Example
In a smart healthcare system:
- Subject: Doctor assigned to a particular department.
- Resource: Patient medical record.
- Action: Read patient record.
- Environment: Doctor is on duty and using an approved hospital network.

A policy may permit access only when the doctor is authorized for that patient and the required contextual conditions are satisfied.

### 6. Advantages
- Provides fine-grained access control.
- Supports context-aware access decisions.
- Suitable for dynamic IoT environments.
- Can enforce least-privilege access.
- Supports flexible policies across different device types and resources.

### 7. Limitations
- Policy design and administration can be complex.
- Accurate and up-to-date attribute information is required.
- Policy evaluation may add processing overhead.
- Incorrect attributes or policies can cause improper access decisions.

### 8. Conclusion
ABAC provides flexible and context-aware access control by evaluating subject, resource, action and environment attributes. It is useful in IoT systems where access requirements frequently depend on changing conditions.

---

## Q8. Explain Identity Lifecycle Management in IoT. [9 Marks]

### 1. Introduction
Identity Lifecycle Management is the process of managing a user or device identity from its creation until its final deletion. In IoT, it ensures that every device and user has a valid identity and appropriate credentials and permissions throughout its operational life.

### 2. Stages of Identity Lifecycle

1. **Identity creation:** A new identity is created for a user or IoT device.
2. **Registration:** Identity information is recorded in the identity management system.
3. **Credential provisioning:** Credentials such as passwords, cryptographic keys or certificates are securely assigned.
4. **Activation:** The identity is enabled for approved use.
5. **Authentication and access:** The identity is verified whenever it requests access to a resource.
6. **Monitoring and maintenance:** Identity attributes, credentials and permissions are reviewed and updated.
7. **Suspension:** The identity is temporarily disabled, for example when suspicious activity is detected.
8. **Deactivation:** The identity is disabled when the user or device no longer requires access.
9. **Deletion:** The identity record and associated credentials are removed or retired according to applicable retention and security requirements.

### 3. Identity Lifecycle Diagram

```text
       Identity Creation
              |
              v
          Registration
              |
              v
    Credential Provisioning
              |
              v
           Activation
              |
              v
   Authentication and Access
              |
              v
    Monitoring / Maintenance
              |
       +------+------+
       |             |
    Continue      Suspend
       |             |
       v             v
    Updates       Review /
       |          Reactivate
       |             |
       +------+------+
              |
              v
          Deactivation
              |
              v
            Deletion
```

### 4. Importance in IoT
- Ensures every connected entity has a managed identity.
- Supports secure onboarding of new devices.
- Helps update credentials and permissions when required.
- Enables quick suspension of compromised identities.
- Prevents decommissioned devices from retaining access.
- Supports auditing and accountability throughout the device lifecycle.

### 5. Conclusion
Identity Lifecycle Management ensures that identities remain valid, secure and appropriately authorized throughout their lifetime. It is an important part of IoT security because devices are frequently added, updated, transferred and decommissioned.

---

## Q9. Explain IEEE 802.1X-Based Network Access Control and Its Components. [8 Marks]

### 1. Introduction
IEEE 802.1X is a port-based Network Access Control (NAC) standard. It provides a framework for authenticating a device or user before allowing access to a protected wired or wireless network.

In IoT, it can be used to control which devices are permitted to connect to an enterprise network.

### 2. Main Components of IEEE 802.1X

1. **Supplicant:** The client device requesting network access. In IoT, this may be a sensor, gateway or other connected device.
2. **Authenticator:** The network device that controls access to the network, commonly a switch or wireless access point.
3. **Authentication Server:** Verifies the supplicant's credentials and makes the authentication decision. A RADIUS server is commonly used for this role.

### 3. Role of EAP and RADIUS
- **Extensible Authentication Protocol (EAP):** Provides a framework for carrying authentication methods between the supplicant and authentication infrastructure.
- **RADIUS:** Commonly carries authentication messages between the authenticator and the authentication server.
- **EAP-TLS:** An example of an EAP method that uses certificates and TLS-based authentication.

### 4. Working of IEEE 802.1X

```text
       Supplicant
     (IoT Device)
           |
     EAPOL Messages
           |
           v
      Authenticator
     (Switch / AP)
           |
      RADIUS Messages
           |
           v
   Authentication Server
       (RADIUS)
           |
    Verify Credentials
           |
      Accept / Reject
           |
           v
      Authenticator
           |
     Permit / Block
      Network Access
```

**Steps:**
1. The IoT device (supplicant) connects to a switch or wireless access point (authenticator).
2. The authenticator requests authentication information.
3. The supplicant responds using EAP messages, commonly carried over the local link using EAPOL.
4. The authenticator forwards the authentication exchange to the authentication server, commonly using RADIUS.
5. The authentication server verifies the credentials using the configured EAP method.
6. The server returns an accept or reject result.
7. The authenticator permits or blocks network access according to the result.

### 5. Advantages
- Prevents unauthenticated devices from obtaining normal network access.
- Provides centralized authentication.
- Supports certificate-based authentication through methods such as EAP-TLS.
- Helps administrators control access to enterprise networks.
- Can support device onboarding and network segmentation when integrated with network policy systems.

### 6. Limitations
- Requires compatible supplicants and network infrastructure.
- Configuration and certificate management can be complex.
- Resource-constrained IoT devices may not support every EAP method.
- Availability of the authentication infrastructure is important.

### 7. Conclusion
IEEE 802.1X provides port-based network access control by authenticating devices before granting network access. Its supplicant, authenticator and authentication server components help protect enterprise and IoT networks from unauthorized connections.

---

## Quick Revision – Unit V

| Topic | Key point to remember |
|---|---|
| Holistic IAM | Complete identity, authentication, authorization, credential and lifecycle management. |
| Identity Management | Creates and maintains user/device identities. |
| Access Management | Decides and enforces resource permissions. |
| IEEE 1609.2 | Security standard for WAVE and vehicular communications. |
| Authorization | Decides what an authenticated entity may do. |
| Access Control | Enforces permit/deny decisions. |
| Naming and Uniqueness | Consistent identifiers and collision avoidance within a defined scope. |
| Account Monitoring | Reviews account activity, logs and suspicious events. |
| ABAC | Evaluates subject, resource, action and environment attributes. |
| Identity Lifecycle | Creation through provisioning, activation, maintenance, suspension, deactivation and deletion. |
| IEEE 802.1X | Port-based network access control using supplicant, authenticator and authentication server. |

### Important Technical Reminders
- Authentication verifies identity; authorization determines permissions.
- Identity Management maintains identities; Access Management controls resource access.
- A MAC address or IP address should not automatically be treated as a permanent, globally unique device identity.
- A digital certificate binds a public key to identity-related information; it is a credential, not merely a name.
- IEEE 802.1X uses EAP for authentication exchanges; RADIUS commonly connects the authenticator to the authentication server.
- IEEE 1609.2 is associated with WAVE/vehicular communications.

### PYQ-Based Preparation Priority
- **Very High:** Holistic IAM (4/5 papers); Identity Management and Access Management (4/5 papers).
- **High:** IEEE 1609.2 (3/5 papers); Authorization and Access Control (3/5 papers); ABAC (3/5 papers).
- **Medium:** Naming Conventions and Uniqueness (2/5 papers); Account Monitoring and Control (2/5 papers).
- **Lower frequency in supplied papers, but in syllabus:** Identity Lifecycle and IEEE 802.1X (each appears as a direct question in 1/5 papers).

Frequency is counted by the supplied papers and indicates revision priority only, not a guarantee of future examination questions.

---

## Syllabus Coverage Checklist

| Unit V syllabus topic | Coverage |
|---|---|
| IAM introduction | Q1 |
| Identity lifecycle | Q8 |
| Naming conventions and uniqueness | Q5 |
| Secure bootstrap | Discussed as a related onboarding requirement; not a separate full answer |
| Credential and attribute provisioning | Q1, Q7, Q8 |
| Account monitoring and control | Q6 |
| Account updates, suspension, deactivation and deletion | Q6, Q8 |
| Passwords, symmetric keys, X.509 certificates and biometrics | Credential examples discussed in Q1 and related answers; not separate full answers |
| IEEE 1609.2 | Q3 |
| New authorization work | Authorization approaches and ABAC covered in Q4 and Q7; emerging research not treated as a separate answer |
| IEEE 802.1X | Q9 |
| PKI | Q1 and Q3 |
| Authorization and access control | Q4 and Q7 |

**Coverage note:** The main PYQ topics have full answers. Some syllabus subtopics are included within broader answers rather than as independent long answers. Prepare the full syllabus, especially credential types, secure bootstrap and PKI, if time permits.
