# Unit IV – Cryptographic Fundamentals for IoT Security Engineering
## Complete Exam-Oriented Answers
**Subject:** Internet of Things and Embedded Security (410401)  
**Pattern:** SPPU Computer Engineering  
**Coverage:** Unit IV – Cryptographic Fundamentals for IoT Security Engineering

> Answers are written in simple technical English and structured for SPPU 8–9 mark questions. Diagrams are kept simple and suitable for reproducing in the examination.

---

## Q1. Explain the Phases of Cryptographic Key Management. [9 Marks]

### 1. Introduction
Cryptographic keys are used by encryption, decryption, authentication and digital signature mechanisms. If keys are generated, stored or distributed insecurely, even a strong cryptographic algorithm may fail to protect the IoT system.

**Cryptographic Key Management** is the process of handling cryptographic keys securely throughout their complete lifecycle, from generation to final destruction.

### 2. Phases of Cryptographic Key Management

**1. Key Generation**
- Key generation is the process of creating cryptographic keys.
- Keys must be generated using a cryptographically secure random number generator.
- The key length and algorithm must be suitable for the required security level.
- Weak or predictable keys can be guessed or discovered by attackers.

**2. Key Establishment**
- Key establishment is the process by which two or more parties obtain a common cryptographic key securely.
- It can be performed using key transport or key agreement methods.
- The established key is then used for secure communication between IoT devices or services.

**3. Key Derivation**
- Key derivation creates one or more cryptographic keys from an existing secret, such as a master key or shared secret.
- A Key Derivation Function (KDF) is used for this purpose.
- Different derived keys may be used for encryption, authentication or separate communication sessions.

**4. Key Storage**
- Cryptographic keys must be stored securely to prevent unauthorized access.
- Keys may be stored in secure elements, trusted platform modules or protected hardware/software storage.
- Access to keys should be restricted to authorized components.
- Keys should not be stored in plain text or exposed in logs.

**5. Key Escrow**
- Key escrow means securely storing a copy of selected cryptographic keys or recovery material with an authorized trusted entity.
- It may support recovery when a key is lost, subject to organizational policy and legal requirements.
- Escrow must be strongly protected because unauthorized access to escrowed keys can expose protected information.
- Not every IoT key is suitable for escrow; the decision depends on the key's purpose and security policy.

**6. Key Lifetime**
- Key lifetime defines the period during which a cryptographic key is valid and permitted for use.
- Keys should be rotated or replaced according to security policy.
- A key must be revoked or replaced if it is compromised.
- Expired keys should not be used for new operations.

**7. Key Zeroization**
- Zeroization is the secure removal of cryptographic keys from memory or storage.
- It is performed when a key expires, is compromised or is no longer required.
- The aim is to prevent recovery or unauthorized use of the old key.

**8. Key Accounting and Management**
- This phase maintains records of key creation, distribution, use, rotation, revocation and destruction.
- It tracks key ownership, status and authorized usage.
- Proper records support auditing, accountability and security monitoring.

### 3. Key Management Lifecycle Diagram

```text
        Key Generation
              |
       Key Establishment
              |
        Key Derivation
              |
          Key Storage
              |
         Key Usage
              |
         Key Lifetime
              |
      Rotation / Revocation
              |
        Key Zeroization

   Key Escrow and Key Accounting
   support the lifecycle as required.
```

### 4. Importance of Key Management in IoT
- Protects cryptographic keys from theft and unauthorized use.
- Enables secure communication between IoT devices.
- Supports confidentiality, integrity and authentication.
- Helps replace expired or compromised keys.
- Maintains accountability through key records.
- Reduces the risk of security failure caused by weak key handling.

### 5. Conclusion
Cryptographic Key Management protects keys throughout their lifecycle. Secure generation, establishment, derivation, storage, controlled lifetime, zeroization and accounting are essential for maintaining the security of IoT systems.

**Quick Revision:** Generation → Establishment → Derivation → Storage → Usage/Lifetime → Rotation or Revocation → Zeroization. Escrow and accounting provide additional controlled recovery and tracking where required.

---

## Q2. Explain Digital Signature and the Steps Involved in Creating a Digital Signature. [9 Marks]

### 1. Introduction
In IoT systems, devices and applications exchange messages over networks that may not be trusted. A receiver must be able to verify who sent a message and whether the message was modified during transmission.

A **Digital Signature** is a cryptographic mechanism based on asymmetric cryptography. It helps verify the authenticity and integrity of a digital message or document.

A digital signature is created using the sender's private key and verified using the corresponding public key.

### 2. Objectives of Digital Signature
- **Authentication:** Helps verify the identity associated with the signing key.
- **Integrity:** Helps detect whether the signed message has been modified.
- **Non-repudiation support:** Provides evidence that a message was signed using a particular private key. Its strength depends on secure private-key control, identity binding and applicable legal or operational conditions.

### 3. Steps Involved in Creating a Digital Signature

**Step 1: Prepare the Message**
- The sender prepares the original message or data.
- The message may contain IoT sensor data, a command or a transaction record.

**Step 2: Generate Message Digest**
- A cryptographic hash function is applied to the message.
- It produces a fixed-length hash value called a message digest.
- A small change in the message normally produces a different digest.

**Step 3: Create the Digital Signature**
- The sender uses a digital signature algorithm with their private key and the message digest.
- The algorithm produces the digital signature.
- The private key must remain secret and under the control of the authorized signer.

**Step 4: Send Message and Signature**
- The sender transmits the original message along with the digital signature.
- The sender may also provide a certificate or other information that helps the receiver obtain and trust the corresponding public key.

**Step 5: Calculate Hash at Receiver Side**
- The receiver obtains the message and applies the same agreed hash function.
- A new message digest is calculated from the received message.

**Step 6: Verify the Signature**
- The receiver uses the sender's public key and the appropriate verification algorithm.
- The verification algorithm checks whether the signature is valid for the received message.
- The receiver also needs to establish that the public key belongs to the claimed sender, commonly through a trusted certificate.

**Step 7: Accept or Reject the Message**
- If verification succeeds and the public key is trusted, the receiver has evidence of message integrity and authenticity.
- If verification fails, the message must be treated as invalid or potentially modified.

### 4. Digital Signature Diagram

```text
             SENDER
                |
          Original Message
                |
         Apply Hash Function
                |
         Message Digest
                |
     Sign using Sender's Private Key
                |
        Digital Signature
                |
       Send Message + Signature
                |
        ---------------------
                |
             RECEIVER
                |
       Receive Message + Signature
                |
       Apply Hash Function to Message
                |
       Verify Signature using
          Sender's Public Key
                |
         Verification Result
                |
       Valid / Invalid Message
```

### 5. Advantages of Digital Signature
- Helps verify the authenticity of messages.
- Detects unauthorized modification of data.
- Supports trusted communication between IoT devices and services.
- Provides evidence useful for accountability and audit.
- Reduces the possibility of accepting forged messages when keys and certificates are properly managed.

### 6. Applications in IoT
- Verifying firmware and software updates.
- Authenticating commands sent to connected devices.
- Signing sensor reports and transaction records.
- Securing communication in smart transportation and industrial IoT.
- Verifying digital certificates and signed configuration files.

### 7. Conclusion
A digital signature uses asymmetric cryptography to provide message integrity and authentication. The sender signs the message digest with a private key, and the receiver verifies the signature using the corresponding trusted public key. It is an important security mechanism for trustworthy IoT communication.

**Quick Revision:** Message → Hash → Sign with private key → Send message and signature → Hash at receiver → Verify with public key.

---

## Q3. Explain the Principles of a Cryptographic Module for IoT Security. [9 Marks]

### 1. Introduction
IoT devices use cryptographic operations to protect data, authenticate devices and secure communication. These operations are performed by a **Cryptographic Module**, which may be implemented using hardware, software, firmware or a combination of them.

A cryptographic module is a component that performs cryptographic functions such as encryption, decryption, hashing, digital signatures and key management. It must be designed and operated securely to protect cryptographic keys and sensitive information.

### 2. Principles of a Cryptographic Module

**1. Secure Cryptographic Boundary**
- The module should have a clearly defined boundary that separates its protected functions and sensitive information from the external environment.
- Access to internal cryptographic functions and key material must be controlled.
- The boundary helps define what is included in the security assessment.

**2. Use of Approved Cryptographic Algorithms**
- The module should use well-established and appropriately approved cryptographic algorithms.
- Suitable algorithms and key sizes should be selected according to security requirements.
- Weak, obsolete or custom-designed algorithms should be avoided.

**3. Key Protection**
- Cryptographic keys are highly sensitive and must be protected from unauthorized access.
- Keys should be generated, stored, used and destroyed securely.
- Secure hardware such as a secure element may be used when supported by the IoT device.

**4. Access Control and Authentication**
- Only authorized users, processes or device components should be allowed to use cryptographic functions.
- Authentication and permission checks should be applied before sensitive operations.
- Administrative access must be restricted.

**5. Secure Random Number Generation**
- Random values are required for key generation, nonces, initialization values and other cryptographic operations.
- The module should use a cryptographically secure random number generator.
- Predictable random values can weaken the security of cryptographic systems.

**6. Self-Testing and Error Handling**
- The module should perform suitable self-tests to check the correct operation of important cryptographic functions.
- Errors should be handled securely.
- Failure of critical tests should prevent unsafe cryptographic operation according to the module's security policy.

**7. Physical and Logical Protection**
- Hardware modules should be protected against physical tampering where required.
- Software and firmware modules should be protected against unauthorized modification and access.
- Debug interfaces and unnecessary access paths should be disabled or secured.

**8. Secure Configuration and Lifecycle Management**
- The module should be initialized and configured according to a defined security policy.
- Firmware updates and configuration changes must be authenticated and controlled.
- Keys and sensitive data must be securely removed when no longer required.

**9. Security Assurance and Documentation**
- The module's functions, interfaces, security policy and limitations should be documented.
- Testing and assessment should provide confidence that the module operates as intended.
- Changes to the module should be reviewed and tested.

### 3. Basic Cryptographic Module Structure

```text
          IoT Application
                |
       Authentication / Access
              Control
                |
      +-----------------------+
      |  Cryptographic Module |
      |                       |
      |  Encryption/Decryption|
      |  Hashing / MAC        |
      |  Digital Signatures   |
      |  Key Management       |
      |  Secure Random Number |
      |  Self-Tests           |
      +-----------------------+
                |
       Protected Key Storage
                |
          Secure Hardware
       (where available)
```

### 4. Importance in IoT
- Protects keys and sensitive cryptographic information.
- Supports secure communication and device authentication.
- Reduces the risk of unauthorized cryptographic operations.
- Helps detect failures and unauthorized modification.
- Provides a trusted foundation for other IoT security controls.

### 5. Conclusion
A cryptographic module provides essential security functions for IoT systems. A secure boundary, approved algorithms, key protection, access control, secure random generation, self-testing and lifecycle protection help ensure that cryptographic operations are performed safely.

**Quick Revision:** Secure boundary, approved algorithms, key protection, access control, secure RNG, self-tests, physical/logical protection and lifecycle assurance.

---

## Q4. Explain Cryptographic Controls Used in IoT Messaging Protocols. [9 Marks]

### 1. Introduction
IoT devices communicate using messaging protocols to exchange sensor readings, commands and status information. Since communication may pass through untrusted networks, cryptographic controls are required to protect messages from unauthorized reading, modification and impersonation.

Different IoT protocols use different security mechanisms according to their communication model and transport.

### 2. Cryptographic Controls in MQTT
**MQTT (Message Queuing Telemetry Transport)** is a lightweight publish-subscribe messaging protocol commonly used in IoT.

- MQTT communication commonly uses **TLS (Transport Layer Security)** to protect the connection between clients and the broker.
- TLS provides encryption, integrity protection and authentication of the server; client certificate authentication can also be configured.
- Username/password authentication may be used at the MQTT application layer, but it should be protected by TLS.
- Access control lists or broker authorization policies restrict which clients can publish or subscribe to particular topics.

### 3. Cryptographic Controls in CoAP
**CoAP (Constrained Application Protocol)** is a lightweight protocol designed for constrained devices and commonly operates over UDP.

- **DTLS (Datagram Transport Layer Security)** can secure CoAP communication over datagram transport.
- DTLS provides confidentiality, integrity and peer authentication according to the selected cipher suite and configuration.
- CoAP can also use OSCORE (Object Security for Constrained RESTful Environments) to provide end-to-end protection of CoAP messages at the application layer.
- Authentication and authorization policies help restrict access to resources.

### 4. Cryptographic Controls in DDS
**DDS (Data Distribution Service)** is a data-centric publish-subscribe middleware used in real-time and distributed systems.

- DDS Security defines security mechanisms for DDS communication.
- It supports authentication of participants and access control for publishing and subscribing.
- Cryptographic protection can provide confidentiality and integrity for exchanged data.
- Governance and permissions documents define security rules for domains, topics and participants.

### 5. Cryptographic Controls in REST-Based Communication
**REST (Representational State Transfer)** is an architectural style commonly used to design web APIs. IoT applications often use RESTful APIs to exchange data.

- REST API communication commonly uses **HTTPS**, which is HTTP protected by TLS.
- TLS encrypts communication and helps protect data integrity.
- Server certificates help clients authenticate the server.
- Mutual TLS may be used when both client and server need certificate-based authentication.
- API tokens, OAuth-based access tokens or other credentials may be used for application-level authorization. They should be transmitted over a protected connection.

### 6. Comparison of Cryptographic Controls

| Protocol / Architecture | Common Security Mechanism | Main Protection |
|---|---|---|
| MQTT | TLS | Secure client-broker connection, encryption and integrity |
| CoAP | DTLS; OSCORE where suitable | Datagram or end-to-end message protection |
| DDS | DDS Security | Participant authentication, access control and message protection |
| RESTful APIs | HTTPS using TLS | Secure API communication and server authentication |

### 7. General Cryptographic Controls for IoT Messaging
- **Encryption:** Prevents unauthorized persons from reading transmitted data.
- **Integrity Protection:** Detects unauthorized modification of messages.
- **Authentication:** Verifies communicating devices, clients or servers.
- **Digital Certificates:** Bind public keys to identities and support certificate-based authentication.
- **Key Management:** Ensures secure generation, distribution, storage, rotation and revocation of keys.
- **Access Control:** Restricts which devices and users can publish, subscribe or access resources.
- **Replay Protection:** Uses protocol mechanisms such as sequence numbers, nonces or freshness checks to reduce replay attacks.

### 8. Conclusion
Cryptographic controls protect IoT messages during communication. MQTT commonly uses TLS, CoAP can use DTLS or OSCORE, DDS uses DDS Security, and RESTful APIs commonly use HTTPS with TLS. The correct mechanism depends on the protocol, device limitations and required security level.

**Quick Revision:** MQTT–TLS; CoAP–DTLS/OSCORE; DDS–DDS Security; REST API–HTTPS/TLS.

---

## Q5. Explain Cryptographic Controls Used in ZigBee. [9 Marks]

### 1. Introduction
ZigBee is a low-power, low-data-rate wireless communication technology designed for IoT and other resource-constrained applications. It is commonly used in smart homes, industrial monitoring, smart lighting and sensor networks.

ZigBee uses cryptographic mechanisms to protect communication, authenticate devices and prevent unauthorized access to the network.

### 2. Cryptographic Controls in ZigBee

**1. AES-128 Encryption**
- ZigBee security commonly uses the Advanced Encryption Standard (AES) with a 128-bit key.
- AES is a symmetric-key cryptographic algorithm.
- It protects data by converting readable information into encrypted form.
- A device with the correct key can decrypt and read the protected message.

**2. Network Key**
- A network key is shared among authorized devices in a ZigBee network.
- It is used to protect network-layer communication.
- The network key must be distributed and stored securely.
- If the network key is compromised, the security of network communication may be affected.

**3. Link Key**
- A link key is used to provide security between specific devices or between a device and a trusted authority, depending on the ZigBee security configuration.
- It can support protection of application-layer communication.
- Link keys help provide more specific device-to-device security than a single shared network key.

**4. Trust Center**
- The Trust Center is a trusted entity responsible for important security functions in a ZigBee network.
- It can control device joining and manage security key distribution.
- It helps ensure that only authorized devices become members of the network.
- The Trust Center itself must be strongly protected.

**5. Message Integrity Code (MIC)**
- ZigBee uses a Message Integrity Code to help detect unauthorized modification of transmitted frames.
- The MIC is generated and verified using cryptographic authentication mechanisms.
- It helps the receiver determine whether the message has been altered.

**6. Frame Counters and Replay Protection**
- Security frame counters help detect replayed messages.
- A receiver checks the freshness of received secured frames.
- Previously accepted or stale frames can be rejected according to the security rules.
- This helps prevent attackers from recording and retransmitting old messages.

**7. Secure Key Management**
- Keys must be securely generated, distributed, stored and updated.
- Devices should protect key material from unauthorized access.
- Compromised keys should be replaced according to the network security policy.

### 3. Working of ZigBee Security

1. A device requests to join the ZigBee network.
2. The Trust Center checks whether the device is authorized.
3. Appropriate network or link key material is provided securely according to the security configuration.
4. The device uses the key to protect outgoing communication.
5. The receiver verifies the message integrity and security information.
6. Valid messages are accepted, while invalid or replayed messages are rejected.

### 4. ZigBee Security Diagram

```text
          New ZigBee Device
                  |
          Request to Join
                  |
             Trust Center
                  |
        Device Authorization
                  |
        Secure Key Distribution
                  |
          ZigBee Network
                  |
       AES-128 Protected Frames
                  |
       MIC / Frame Counter Check
                  |
        Accept Valid Message
```

### 5. Advantages of ZigBee Cryptographic Controls
- Protects wireless communication using encryption.
- Helps authenticate and authorize joining devices.
- Detects message modification through integrity protection.
- Reduces replay attacks using frame counters.
- Supports secure communication in low-power IoT networks.

### 6. Limitations and Security Considerations
- Security depends on correct key generation, distribution and storage.
- Compromise of a shared network key can affect multiple devices.
- Weak device configuration or insecure joining procedures can reduce protection.
- The Trust Center and key-management process must be secured.
- Actual features and details can vary with ZigBee version and security configuration.

### 7. Conclusion
ZigBee uses AES-128 encryption, network and link keys, a Trust Center, message integrity checks and frame counters to protect wireless IoT communication. Secure key management and proper device authorization are essential for effective ZigBee security.

**Quick Revision:** AES-128, Network Key, Link Key, Trust Center, MIC, Frame Counter and Secure Key Management.

---

## Q6. Explain the Use of Cryptographic Primitives in IoT Security. [9 Marks]

### 1. Introduction
IoT devices exchange sensitive information such as sensor readings, user data and control commands. Cryptographic primitives are basic mathematical techniques used to build security mechanisms that protect this information.

A **Cryptographic Primitive** is a fundamental cryptographic operation used to provide services such as confidentiality, integrity, authentication and secure key generation.

### 2. Major Cryptographic Primitives

**1. Symmetric Encryption**
- Symmetric encryption uses the same secret key for encryption and decryption.
- The sender encrypts data using the secret key, and the receiver decrypts it using the same key.
- It is generally efficient and suitable for resource-constrained IoT devices.
- Example: AES.
- **Use:** Protects sensor data and communication confidentiality.

**2. Asymmetric Encryption**
- Asymmetric cryptography uses a mathematically related public key and private key.
- The public key may be shared, while the private key must be kept secret.
- Depending on the algorithm and scheme, it can support encryption/key establishment or digital signatures.
- Examples include RSA and elliptic-curve cryptography.
- **Use:** Supports secure key establishment and public-key-based security mechanisms.

**3. Cryptographic Hash Functions**
- A hash function converts input data of any practical length into a fixed-length digest.
- A secure cryptographic hash is designed to make it computationally difficult to find collisions or recover the original input.
- Examples: SHA-256 and SHA-3.
- **Use:** Detects changes in data when the digest is securely compared or used within an authenticated mechanism.

**4. Digital Signatures**
- Digital signatures use asymmetric cryptography.
- The signer creates a signature using a private key, and the receiver verifies it using the corresponding public key.
- They support authenticity and integrity verification.
- **Use:** Verify firmware updates, commands and signed IoT records.

**5. Message Authentication Code (MAC)**
- A MAC is a cryptographic value generated using a secret key and a message.
- The receiver uses the shared secret key to verify the MAC.
- It provides message integrity and authentication between parties that share the key.
- HMAC is a widely used construction based on a cryptographic hash function.
- **Use:** Protects messages exchanged between trusted IoT devices.

**6. Random Number Generation**
- Cryptographic systems require unpredictable random values.
- A Cryptographically Secure Pseudorandom Number Generator (CSPRNG) is used to generate suitable random values.
- Randomness is important for keys, nonces and other cryptographic parameters.
- **Use:** Helps prevent predictable keys and repeated security values.

**7. Ciphersuites**
- A ciphersuite is a defined combination of cryptographic algorithms and parameters used by a secure protocol.
- It may specify key exchange or authentication, encryption and integrity mechanisms.
- The selected ciphersuite determines the cryptographic protection used in a session.
- **Use:** Secure protocols such as TLS negotiate suitable cryptographic algorithms for communication.

### 3. Summary Table

| Primitive | Main Purpose | IoT Application |
|---|---|---|
| Symmetric encryption | Confidentiality | Protect sensor data |
| Asymmetric cryptography | Public-key operations and key establishment | Device authentication and secure key exchange |
| Hash function | Data fingerprint / change detection | Firmware and data integrity checks |
| Digital signature | Authenticity and integrity verification | Signed firmware and commands |
| MAC / HMAC | Integrity and shared-key authentication | Device-to-device message protection |
| Secure random generation | Unpredictable values | Key, nonce and session generation |
| Ciphersuite | Defines protocol cryptographic algorithms | Secure communication sessions |

### 4. How Cryptographic Primitives Work Together

```text
        IoT Application Data
                 |
       +---------+----------+
       |         |          |
   Encryption   Hash       MAC
       |         |          |
 Confidentiality Integrity  Authentication
       |         |          |
       +---------+----------+
                 |
       Secure Communication

   Digital Signature: verifies signed data
   Secure RNG: generates unpredictable values
   Ciphersuite: selects protocol algorithms
```

### 5. Importance in IoT
- Protects confidential sensor and user data.
- Detects unauthorized changes to messages.
- Helps authenticate devices and communication partners.
- Supports secure firmware updates and key establishment.
- Provides building blocks for secure communication protocols.
- Can be selected according to device processing, memory and power limitations.

### 6. Conclusion
Cryptographic primitives are the basic building blocks of IoT security. Encryption, hashes, digital signatures, MACs, secure random number generation and ciphersuites work together to protect data, verify identities and secure communication.

**Quick Revision:** Encryption = confidentiality; Hash = digest; Signature = public-key authenticity/integrity; MAC = shared-key integrity/authentication; RNG = unpredictability; Ciphersuite = algorithm combination.

---

## Q7. Explain Key Derivation and Key Lifetime in IoT Security. [9 Marks]

### 1. Introduction
IoT systems use cryptographic keys to secure communication and protect sensitive data. A key must be generated and used securely, and it should not remain active longer than required.

**Key Derivation** is the process of generating one or more cryptographic keys from an existing secret, such as a master key or shared secret, using a Key Derivation Function (KDF).

**Key Lifetime** is the period during which a cryptographic key is valid and authorized for use.

### 2. Key Derivation

Key derivation is useful when an IoT system needs multiple keys for different purposes without independently distributing every key.

### 3. Working of Key Derivation

**1. Input Secret**
- The process begins with a secret value such as a master key or shared secret.
- The input secret must be protected from unauthorized access.

**2. Provide Context Information**
- Additional information such as a salt, session identifier or protocol context may be provided to the KDF.
- Context helps derive different keys for different purposes or sessions.

**3. Apply Key Derivation Function**
- A suitable KDF processes the input secret and context.
- It produces cryptographic key material of the required length.
- Examples of KDF constructions include HKDF and PBKDF2, used in appropriate contexts.

**4. Generate Derived Keys**
- One or more derived keys are produced.
- Different keys may be assigned to encryption, authentication or separate communication directions.
- Using separate keys for separate purposes helps reduce unwanted key reuse.

**5. Securely Store and Use Derived Keys**
- Derived keys are stored and used according to the system's security policy.
- They must be protected and destroyed when no longer required.

### 4. Key Derivation Diagram

```text
          Master Secret
                |
       Context / Salt / Info
                |
       Key Derivation Function
                |
       +--------+---------+
       |        |         |
    Key 1     Key 2     Key 3
  Encryption  MAC     Session Use
```

### 5. Key Lifetime

Key lifetime defines how long a key can be used. It helps reduce the risk associated with long-term use of the same key.

### 6. Stages of Key Lifetime

**1. Key Generation**
- A new key is created using a secure random process or an approved key-establishment procedure.

**2. Key Activation**
- The key is approved and made available for its intended cryptographic purpose.
- Its validity period and permitted use are defined.

**3. Key Usage**
- The key is used only for authorized operations.
- Usage should follow defined limits and security policies.

**4. Key Rotation**
- A key is replaced periodically or after a defined usage limit.
- Rotation reduces the exposure associated with long-term key use.

**5. Key Expiration**
- The key becomes invalid after its defined lifetime.
- Expired keys must not be used for new operations.

**6. Key Revocation**
- A key is revoked before its normal expiration if it is compromised or no longer trusted.
- Systems must be informed so that the revoked key is no longer accepted.

**7. Key Destruction**
- The key is securely erased when it is no longer required.
- Zeroization helps prevent recovery of old key material.

### 7. Key Lifetime Diagram

```text
       Key Generation
              |
        Key Activation
              |
          Key Usage
              |
        Key Rotation
              |
       Expiration / Revocation
              |
       Secure Key Destruction
```

### 8. Importance in IoT
- Key derivation reduces the need to distribute many independent keys.
- Separate derived keys can be used for different security purposes.
- Key lifetime limits the period of exposure if a key is compromised.
- Rotation and revocation help maintain secure communication.
- Secure destruction prevents reuse or recovery of old keys.

### 9. Conclusion
Key Derivation generates suitable keys from an existing secret using a KDF, while Key Lifetime controls the period for which a key can be used. Both are important parts of cryptographic key management in IoT systems.

**Quick Revision:** Key Derivation = Master Secret + Context → KDF → Derived Keys. Key Lifetime = Generation → Activation → Usage → Rotation → Expiration/Revocation → Destruction.

---

## Q8. Explain Cryptographic Controls Built into IoT Messaging Protocols. [9 Marks]

### 1. Introduction
IoT messaging protocols allow connected devices, gateways and applications to exchange information. Messages may contain sensitive sensor data or control commands, so security mechanisms are required to protect communication.

Cryptographic controls built into or used alongside messaging protocols provide confidentiality, integrity, authentication and protection against unauthorized access.

### 2. MQTT Security Controls
MQTT is a lightweight publish-subscribe messaging protocol in which clients exchange messages through a broker.

- **TLS:** MQTT commonly uses TLS to protect the connection between a client and broker.
- **Encryption:** TLS encrypts transmitted data and protects confidentiality.
- **Authentication:** Server certificates authenticate the broker; client certificates or other credentials can authenticate clients.
- **Authorization:** Broker access-control policies restrict publishing and subscribing to topics.
- **Integrity:** TLS protects data against unauthorized modification during transmission.

### 3. CoAP Security Controls
CoAP is a lightweight web transfer protocol designed for constrained devices and commonly uses UDP.

- **DTLS:** Provides security for CoAP communication over datagram transport.
- **OSCORE:** Provides end-to-end protection of CoAP messages at the application layer in suitable deployments.
- **Authentication:** Devices and services can authenticate communication partners using supported credentials.
- **Integrity and Confidentiality:** Cryptographic protection helps prevent message modification and unauthorized reading.
- **Access Control:** Resource permissions restrict unauthorized operations.

### 4. DDS Security Controls
DDS is a data-centric publish-subscribe middleware used in distributed and real-time systems.

- **Authentication:** Verifies the identity of participants joining a DDS domain.
- **Access Control:** Controls which participants can publish or subscribe to topics.
- **Cryptographic Protection:** Provides confidentiality and integrity protection for DDS communication.
- **Governance and Permissions:** Define security rules and permitted operations.
- **Secure Communication:** Helps protect data exchanged among distributed IoT components.

### 5. RESTful API Security Controls
REST is an architectural style commonly used to build web APIs. IoT devices and applications often communicate with RESTful services.

- **HTTPS/TLS:** Protects HTTP communication using encryption and integrity protection.
- **Certificate Validation:** Helps the client verify the identity of the server.
- **Mutual TLS:** Can authenticate both client and server using certificates.
- **Token-Based Authorization:** API access tokens can represent permissions granted to a client.
- **Access Control:** Server-side policies determine which resources and operations are allowed.

### 6. Comparison Table

| Messaging Protocol / Architecture | Security Control | Purpose |
|---|---|---|
| MQTT | TLS, client authentication, broker ACLs | Secure broker connection and topic access |
| CoAP | DTLS, OSCORE, resource access policies | Secure datagram and end-to-end message exchange |
| DDS | DDS Security, authentication and permissions | Secure participants and data distribution |
| RESTful API | HTTPS/TLS, certificates, access tokens | Protect API communication and control API access |

### 7. General Security Services
1. **Confidentiality:** Encryption prevents unauthorized persons from reading messages.
2. **Integrity:** Cryptographic checks detect unauthorized message modification.
3. **Authentication:** Verifies the identity of devices, clients or servers.
4. **Authorization:** Determines which resources or operations are permitted.
5. **Replay Protection:** Freshness values, sequence numbers or protocol-specific mechanisms help reject repeated old messages.
6. **Key Management:** Keys and certificates must be securely provisioned, rotated and revoked.

### 8. Diagram

```text
          IoT Device / Client
                  |
          Messaging Protocol
                  |
      +-----------+-----------+
      |           |           |
     MQTT        CoAP        DDS
      |           |           |
     TLS      DTLS/OSCORE  DDS Security
      |           |           |
      +-----------+-----------+
                  |
         Secure Message Exchange
                  |
        Authentication / Integrity
           / Confidentiality
                  |
          IoT Service / Broker
```

### 9. Conclusion
IoT messaging protocols use different cryptographic controls according to their communication requirements. MQTT commonly uses TLS, CoAP uses DTLS or OSCORE, DDS uses DDS Security, and RESTful APIs use HTTPS/TLS. Correct configuration, authentication, access control and key management are necessary for secure message exchange.

**Quick Revision:** MQTT–TLS; CoAP–DTLS/OSCORE; DDS–DDS Security; REST–HTTPS/TLS.

---

## Unit IV – Coverage Checklist

| Syllabus topic | Answer |
|---|---|
| Cryptography and its role in IoT | Q6 |
| Cryptographic primitives | Q6 |
| Symmetric and asymmetric encryption | Q6 |
| Hashes, digital signatures and MACs | Q2, Q6 |
| Random number generation | Q3, Q6 |
| Ciphersuites | Q6 |
| Cryptographic module principles | Q3 |
| Key management: generation, establishment, derivation, storage, escrow, lifetime, zeroization, accounting | Q1, Q7 |
| Cryptographic controls in ZigBee | Q5 |
| Cryptographic controls in messaging protocols | Q4, Q8 |
| MQTT, CoAP, DDS and REST | Q4, Q8 |
| Future directions | Not developed as a separate answer in this set; add when the specific syllabus expectation or question wording is available. |

**Preparation note:** Q4 and Q8 cover closely related messaging-protocol security controls. They are retained as separate question phrasings for PYQ practice, but their core content overlaps. The syllabus mentions future directions; no separate detailed future-directions answer has been added here.
