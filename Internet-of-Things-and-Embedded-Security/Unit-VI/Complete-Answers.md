# Unit VI – Identity Management Models
## Complete SPPU Exam Answers | Internet of Things and Embedded Security (410401)

These answers are prepared for the supplied Unit VI syllabus and the five previous-year papers reviewed for this subject. Answers are structured for 8–9 marks, with simple explanations and reproducible diagrams.

---

## Q1. Explain Local Identity Management Model in IoT. [9 Marks]

### 1. Introduction
Local Identity Management is an identity management model in which identities of users and IoT devices are created, stored, verified and managed within a local system or organization. A local identity server or administrator controls registration, authentication and access permissions.

For example, a smart home may maintain local identities for its owner, family members, sensors and smart appliances through a local hub.

### 2. Main Features
1. **Local identity repository:** User and device identity information is stored within the local system.
2. **Local authentication:** The local server or gateway verifies credentials before allowing access.
3. **Local authorization:** Permissions are assigned according to the user's or device's role and requirements.
4. **Administrative control:** A local administrator can create, update, suspend or delete identities.
5. **Limited external dependency:** Authentication can operate without contacting an external identity provider, provided the local infrastructure is available.
6. **Privacy and control:** Identity information can remain within the organization or local network.
7. **Device-specific management:** Each IoT device can be registered and assigned its own credentials and permissions.

### 3. Working of Local Identity Management

```text
 User / IoT Device
        |
        v
 Identity Registration
        |
        v
 Local Identity Repository
        |
        v
 Local Authentication
        |
        v
 Access Control / Authorization
        |
   +----+----+
   |         |
 Allow      Deny
   |
   v
 IoT Resource / Service
```

**Steps:**
1. The administrator registers a user or IoT device in the local system.
2. A unique local identity is created and credentials are assigned.
3. The user or device requests access to an IoT resource.
4. The local identity service verifies the submitted credentials.
5. The access-control mechanism checks the assigned permissions.
6. Access is granted or denied according to the local policy.
7. The administrator maintains the identity and updates or revokes it when required.

### 4. Advantages
- Provides direct control over identities and permissions.
- Can improve privacy because identity data need not be shared with external providers.
- Reduces dependence on internet connectivity or remote identity services.
- Suitable for small IoT deployments and isolated environments.
- Local administration can make access decisions quickly.

### 5. Limitations
- Managing identities separately across many locations can become difficult.
- Duplicate identities may arise when multiple systems are not coordinated.
- Scaling to a large, distributed IoT environment can increase administration effort.
- Users may need separate accounts for different systems.
- Availability depends on the local identity server or gateway.

### 6. Applications
- Smart homes and building automation.
- Small industrial IoT networks.
- Local healthcare monitoring systems.
- IoT installations that must continue operating during internet outages.

### 7. Conclusion
The Local Identity Management Model provides organization-level control over user and device identities. It is useful where privacy, local administration and reduced dependence on external services are important, but it may be less suitable for very large and widely distributed environments.

---

## Q2. Explain Network Identity Management Model in IoT. [9 Marks]

### 1. Introduction
Network Identity Management is a model in which users and IoT devices are identified and authenticated through identity services available over a network. A network identity server or authentication service verifies an entity before it is allowed to access network resources.

It is not simply the use of an IP address. It refers to managing and verifying an entity's identity through network-based identity infrastructure.

### 2. Main Features
1. **Network-based identity service:** Identity information is maintained or verified through a network-accessible service.
2. **Centralized authentication:** A common authentication server can verify multiple users and devices.
3. **Network access control:** Only authenticated and authorized entities are allowed to connect to protected network resources.
4. **Credential management:** Credentials can be issued, updated and revoked through the identity infrastructure.
5. **Scalability:** The same identity service can support a large number of connected devices.
6. **Policy-based access:** Access decisions can be based on roles, permissions and security policies.
7. **Monitoring and auditing:** Authentication attempts and access events can be recorded centrally.

### 3. Working of Network Identity Management

```text
 Users / IoT Devices
         |
         v
   Network Connection
         |
         v
 Network Identity /
 Authentication Server
         |
   Verify Credentials
         |
         v
 Authorization / Policy Check
         |
    +----+----+
    |         |
  Allow      Deny
    |
    v
 Network Resources
```

**Steps:**
1. A user or IoT device is registered with the network identity service.
2. The entity receives an identity and suitable credentials.
3. When it connects to the network, it submits its identity and authentication information.
4. The network identity server verifies the credentials.
5. The authorization mechanism checks whether the entity is permitted to access the requested resource.
6. The network grants or denies access.
7. Authentication and access events may be logged for monitoring and auditing.

### 4. Advantages
- Centralized identity administration simplifies management.
- Supports authentication of many users and IoT devices.
- Makes it easier to apply consistent access policies.
- Can improve monitoring through centralized logs.
- Supports integration with network access-control mechanisms.

### 5. Limitations
- Authentication may be affected if the network or identity server becomes unavailable.
- A compromised identity server can affect many connected devices.
- Centralized identity information requires strong protection.
- Network communication introduces additional security and privacy considerations.

### 6. Applications
- Enterprise IoT networks.
- Campus and office network access.
- Industrial networks with centralized authentication.
- Large sensor and device deployments.

### 7. Conclusion
Network Identity Management uses network-based identity services to authenticate and control users and IoT devices. It offers centralized administration and scalability, but its security and availability depend on protecting the identity infrastructure and network.

---

## Q3. Explain Global Web Identity Management Model. [9 Marks]

### 1. Introduction
Global Web Identity Management allows a user or device to use a recognized digital identity across multiple websites, applications, organizations or services. Instead of maintaining a separate identity for every service, an entity may authenticate through a trusted Identity Provider (IdP).

For example, a user may sign in to multiple applications using an identity account supported by a common identity provider.

### 2. Main Components
1. **User or IoT device:** Entity requesting access to a web-based service.
2. **Identity Provider (IdP):** Authenticates the entity and issues identity information or tokens.
3. **Service Provider (SP) / Relying Party:** Application or service that relies on the IdP's authentication result.
4. **Credentials:** Passwords, cryptographic keys, certificates or other authentication factors.
5. **Identity protocols:** Standards such as OpenID Connect (OIDC) and SAML help exchange authentication information. OAuth 2.0 is primarily an authorization framework and is commonly used with OIDC for authentication.
6. **Access-control system:** Determines which resources or operations the authenticated entity may use.

### 3. Working of Global Web Identity Management

```text
       User / IoT Device
              |
              v
       Requests Web Service
              |
              v
       Service Provider
              |
       Redirect / Request
              |
              v
       Identity Provider
              |
       Authenticate Entity
              |
       Token / Assertion
              |
              v
       Service Provider
              |
       Validate Identity Data
              |
              v
       Authorization Decision
              |
          Access Granted
```

**Steps:**
1. The user or device attempts to access a web service.
2. The service provider redirects or sends an authentication request to a trusted IdP.
3. The IdP verifies the entity using the configured credentials and authentication method.
4. After successful authentication, the IdP issues a token or assertion.
5. The service provider validates the received identity information.
6. The service provider applies its own authorization rules.
7. The entity receives access to the permitted service or resource.

### 4. Important Technologies
- **OpenID Connect (OIDC):** An identity layer built on OAuth 2.0 that enables authentication and communicates user identity information.
- **OAuth 2.0:** An authorization framework used to grant limited access to protected resources.
- **SAML:** A standard for exchanging authentication and authorization-related assertions between parties.
- **Single Sign-On (SSO):** Allows a user to access multiple trusted services after signing in through an identity provider, subject to each service's policies.

### 5. Advantages
- Reduces the need to maintain separate credentials for every service.
- Provides convenient access through SSO.
- Supports interoperability between different organizations and services.
- Can simplify identity administration.
- Supports large-scale web and IoT service ecosystems.

### 6. Limitations
- Users may become dependent on an external identity provider.
- A compromised IdP account can affect access to multiple services.
- Sharing identity attributes creates privacy concerns.
- Integration and trust configuration can be complex.
- Internet or provider availability may affect authentication.

### 7. Conclusion
Global Web Identity Management enables identities to be used across multiple web services through trusted identity providers and standard protocols. It improves convenience and interoperability, but requires strong authentication, privacy protection and secure trust relationships.

---

## Q4. Explain Identity Portrayal in IoT. [9 Marks]

### 1. Introduction
Identity Portrayal refers to the way an entity's identity is represented and presented to other entities or services. In IoT, it describes how a user, sensor, device or application communicates information that allows others to recognize and verify its identity.

Identity portrayal may use identifiers, attributes, credentials and digital certificates.

### 2. Elements of Identity Portrayal
1. **Unique identifier:** A value used to distinguish one entity from another, such as a device ID or UUID.
2. **Identity attributes:** Information describing an entity, such as device type, owner, manufacturer, role or department.
3. **Credentials:** Evidence used to prove identity, such as a password, cryptographic key or certificate.
4. **Digital identity representation:** A structured collection of identifiers and attributes associated with the entity.
5. **Authentication information:** Data used by a verifier to check whether the presented identity is genuine.
6. **Trust information:** Certificates or other trusted records that help establish confidence in the identity.

### 3. Working of Identity Portrayal

```text
   User / IoT Device
          |
          v
   Identity Creation
          |
          v
 Assign Identifier,
 Attributes and Credentials
          |
          v
   Present Identity Data
          |
          v
   Receiver / Verifier
          |
     Verify Identity
          |
          v
 Authorization Decision
          |
      Allow / Deny
```

**Steps:**
1. An identity is created for a user or IoT device.
2. A unique identifier is assigned to distinguish the entity.
3. Relevant attributes, such as device type or assigned role, are associated with the identity.
4. Credentials such as a key or digital certificate are linked to the identity.
5. During communication, the entity presents the required identity information.
6. The receiver verifies the credentials and checks the associated identity data.
7. The system uses the verified identity and applicable policies to make an access decision.

### 4. Importance in IoT
- **Identification:** Helps distinguish one device or user from another.
- **Authentication:** Provides information required to verify an entity.
- **Authorization:** Supports access decisions based on verified identity and attributes.
- **Interoperability:** Standard identity representations help different systems exchange identity information.
- **Device management:** Helps track ownership, status and assigned roles of IoT devices.
- **Security and accountability:** Supports audit records and investigation of device or user activities.

### 5. Examples
- A smart meter presents its device identifier and a certificate to a utility server.
- A healthcare sensor presents its registered device identity before sending patient measurements.
- A user presents an authenticated identity token to access an IoT dashboard.

### 6. Identity Portrayal vs Identity Management

| Identity Portrayal | Identity Management |
|---|---|
| Describes how identity is represented and presented. | Describes how identity is created and maintained. |
| Focuses on identifiers, attributes and credentials presented to others. | Focuses on registration, provisioning, updates and deletion. |
| Used when entities communicate or request access. | Applies throughout the identity lifecycle. |

### 7. Conclusion
Identity portrayal provides a consistent way to represent and present the identity of users and devices. It is important in IoT because secure communication and access control depend on reliable identification and verification.

---

## Q5. Explain Local and Federated Identity Management Models. Compare them. [9 Marks]

### 1. Introduction
Local and Federated Identity Management are two approaches used to manage and authenticate identities.

- **Local Identity Management:** An organization or system manages identities within its own local identity repository.
- **Federated Identity Management:** Two or more independent organizations or systems establish a trust relationship and accept identity information from one another's trusted Identity Providers.

### 2. Local Identity Management Model
In the local model, user and device identities are created, stored and verified by the local organization or system.

**Working:**
1. The administrator registers a user or device locally.
2. The system creates an identity and assigns credentials.
3. The entity requests access to a local resource.
4. The local identity service authenticates the entity.
5. Local access-control rules determine permissions.
6. The system grants or denies access.

```text
 User / Device
      |
      v
 Local Identity Repository
      |
      v
 Local Authentication
      |
      v
 Local Authorization
      |
      v
 Local Resources
```

**Advantages:** Local control, privacy, simpler trust boundaries and reduced dependence on external identity providers.

**Limitations:** Separate accounts may be required across systems, identity duplication may occur, and administration becomes difficult at large scale.

### 3. Federated Identity Management Model
Federated Identity Management allows identities managed by one trusted organization to be accepted by another organization or service. The organization that authenticates the user acts as an Identity Provider (IdP), while the service relying on that authentication is the Service Provider (SP) or Relying Party.

**Working:**
1. A user registers with an identity provider.
2. The user requests access to an external service in a trusted federation.
3. The service redirects the user to the IdP for authentication.
4. The IdP verifies the user's credentials.
5. The IdP issues a trusted token or assertion.
6. The service validates the token or assertion.
7. The service applies its own authorization rules and grants suitable access.

```text
       User
        |
        v
  External Service (SP)
        |
   Authentication Request
        |
        v
 Identity Provider (IdP)
        |
  Authenticate User
        |
 Token / Assertion
        |
        v
 External Service (SP)
        |
 Validate + Authorize
        |
        v
   Protected Resource
```

**Advantages:** Supports Single Sign-On, reduces repeated account creation, improves interoperability and simplifies access across trusted organizations.

**Limitations:** Requires trust agreements and secure configuration; an IdP outage or compromise can affect multiple services; identity sharing may create privacy concerns.

### 4. Difference Between Local and Federated Identity Management

| Local Identity Management | Federated Identity Management |
|---|---|
| Identities are managed within one system or organization. | Identity information is accepted across multiple trusted organizations or systems. |
| Authentication is performed by the local identity service. | Authentication is generally performed by a trusted IdP. |
| Trust is mainly within the local administrative boundary. | Trust is established between federation participants. |
| Users may need separate accounts for different systems. | Users may access multiple services using a federated identity. |
| Easier to control within a small environment. | Useful for collaboration across organizations. |
| External interoperability may be limited. | Designed to support interoperability. |

### 5. Technologies Used
Federated identity systems may use SAML and OpenID Connect for exchanging authentication information. OAuth 2.0 is primarily an authorization framework; OpenID Connect adds an authentication layer on top of OAuth 2.0.

### 6. Conclusion
Local Identity Management provides direct control within one organization, whereas Federated Identity Management enables trusted identity sharing across organizations. The choice depends on the required level of privacy, interoperability, scalability and administrative control.

---

## Q6. Explain User-Centric Identity Management Model in IoT. [9 Marks]

### 1. Introduction
User-Centric Identity Management is an approach in which the user has greater control over their digital identity and personal information. The user can manage identity attributes and decide what information should be shared with a service, subject to the system's security and verification requirements.

In IoT, this approach can help users control how personal data is shared with connected devices and services.

### 2. Main Features
1. **User control:** The user has an active role in managing identity information.
2. **Consent-based sharing:** The user can provide consent before selected identity attributes are shared.
3. **Privacy protection:** Only necessary information should be disclosed to a service.
4. **Identity portability:** Identity information or credentials may be used with more than one compatible service.
5. **Secure authentication:** Cryptographic credentials or other secure methods can be used to prove identity.
6. **Attribute management:** Users can manage relevant identity attributes and permissions.
7. **Transparency:** Users should be able to understand which information is requested and how it is used.

### 3. Working of User-Centric Identity Management

```text
       User
        |
        v
 Create / Manage Identity
        |
        v
 Store Identity Credentials
        |
        v
 Request from IoT Service
        |
        v
 User Reviews Data Request
        |
        v
 Consent and Share Selected
 Identity Attributes
        |
        v
 Service Verifies Information
        |
        v
 Authorization Decision
        |
      Allow / Deny
```

**Steps:**
1. The user creates or obtains a digital identity.
2. Identity attributes and credentials are stored in a suitable identity system or wallet.
3. An IoT service requests specific identity information.
4. The user reviews the request and decides whether to share the requested attributes.
5. Selected information or credentials are presented securely.
6. The service verifies the information.
7. The service applies its authorization policy and provides permitted access.

### 4. Advantages
- Gives users more control over personal identity information.
- Supports consent-based sharing.
- Can reduce unnecessary disclosure of personal data.
- Improves transparency in identity-related transactions.
- Can support identity portability across compatible services.

### 5. Limitations
- Users must protect their identity credentials and devices.
- Managing credentials may be difficult for non-technical users.
- Different services may not support compatible identity standards.
- Lost or compromised credentials require secure recovery or revocation.
- User consent alone does not replace service-side authentication and authorization controls.

### 6. Applications
- Smart healthcare systems where users control selected health information sharing.
- Smart home applications.
- Personal IoT devices and wearable services.
- Digital identity wallets and privacy-focused online services.

### 7. Conclusion
User-Centric Identity Management places the user at the centre of identity control and information sharing. It supports privacy and consent in IoT environments, but requires secure credential handling and interoperable identity systems.

---

## Q7. Explain Hybrid Identity Management Model in IoT. [9 Marks]

### 1. Introduction
Hybrid Identity Management combines two or more identity management approaches, commonly local identity management with centralized, network-based or federated identity services. It allows an organization to retain local control for selected users and devices while using shared identity services for other applications or external access.

### 2. Main Features
1. **Combination of models:** Integrates local identity services with centralized or federated identity infrastructure.
2. **Flexible authentication:** Users and devices may be authenticated locally or through a trusted external identity provider.
3. **Local control:** Sensitive identities or resources can continue to be managed within the organization.
4. **Interoperability:** Federated services can support access across connected organizations.
5. **Scalability:** Central identity services can simplify management across multiple systems.
6. **Policy-based authorization:** Access is decided according to local and shared security policies.
7. **Adaptability:** Different identity mechanisms can be selected according to application requirements.

### 3. Working of Hybrid Identity Management

```text
       Users / IoT Devices
                |
                v
       Hybrid Identity Layer
                |
        +-------+--------+
        |                |
        v                v
 Local Identity     Centralized /
 Management         Federated IdP
        |                |
        v                v
 Local Auth         External Auth
        |                |
        +-------+--------+
                |
                v
       Authorization / Policy
                |
                v
       IoT Resources / Services
```

**Steps:**
1. Users and IoT devices are registered in the appropriate identity system.
2. Local identities are maintained by the organization's local identity service.
3. Identities requiring access to external or shared services may use a centralized or federated IdP.
4. The selected identity service authenticates the user or device.
5. The target service validates the authentication result.
6. Authorization policies determine the allowed resources and operations.
7. Identity records, credentials and permissions are updated or revoked when necessary.

### 4. Advantages
- Combines local administrative control with wider interoperability.
- Can support different security requirements for different resources.
- Provides flexibility for local and external access.
- Can support gradual integration of legacy and modern identity systems.
- May reduce dependence on a single identity approach.

### 5. Limitations
- Integration and configuration are more complex.
- Identity synchronization between systems must be managed carefully.
- Different policies may cause inconsistent access decisions.
- Requires skilled administration and continuous monitoring.
- Trust relationships and credentials must be protected across all components.

### 6. Applications
- Large enterprises using both local systems and cloud services.
- Smart city platforms connecting multiple departments.
- Industrial IoT deployments with local control and remote monitoring.
- Healthcare networks that combine hospital identity systems with external services.

### 7. Conclusion
Hybrid Identity Management combines local control with centralized or federated identity capabilities. It provides flexibility and interoperability for complex IoT environments, but requires careful integration, synchronization and security management.

---

## Quick Revision – Unit VI

| Topic | Key point to remember |
|---|---|
| Local Identity | Identity is created and verified within a local system or organization. |
| Network Identity | Network-based identity services authenticate users and devices for network access. |
| Global Web Identity | Trusted identity providers enable identity use across multiple web services. |
| Identity Portrayal | Describes how identity is represented and presented using identifiers, attributes and credentials. |
| Federated Identity | Multiple trusted organizations accept identity information from one another's IdPs. |
| User-Centric Identity | User has greater control over identity information and consent-based sharing. |
| Hybrid Identity | Combines local identity management with centralized or federated services. |

### Important Protocol Reminder
- OAuth 2.0 is primarily an authorization framework.
- OpenID Connect (OIDC) adds authentication and identity information on top of OAuth 2.0.
- SAML is used to exchange authentication and related identity assertions.
- SSO is a user experience/capability, not a single identity protocol.

### Exam Preparation Priority
- **Very High:** Local Identity, Network Identity, Global Web Identity, Identity Portrayal, Local and Federated Identity.
- **Medium:** User-Centric Identity.
- **Low (but in syllabus):** Hybrid Identity.

PYQ frequency is based on the five supplied papers and should be treated as a revision priority, not a prediction or guarantee.

---

## Syllabus Coverage Checklist

| Unit VI syllabus topic | Coverage in this file |
|---|---|
| Identity management | Covered through all model answers |
| Identity portrayal | Q4 |
| Local identity management | Q1 and Q5 |
| Network identity | Q2 |
| Federated identity | Q5 |
| Global web identity | Q3 |
| User-centric identity | Q6 |
| Hybrid identity | Q7 |

**Preparation note:** The answers focus on the Unit VI topics identified in the supplied syllabus and PYQ set. The priority labels are study guidance only; prepare all syllabus topics where time permits.
