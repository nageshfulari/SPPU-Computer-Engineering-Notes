# Unit III – The IoT Security Lifecycle
## Complete Exam-Oriented Answers
**Subject:** Internet of Things and Embedded Security (410401)  
**Pattern:** SPPU Computer Engineering  
**Coverage:** Unit III – The IoT Security Lifecycle

> Answers are written in simple technical English and structured for 8–9 mark SPPU questions. Diagrams are kept simple so they can be reproduced in the examination.

---

## Q1. Explain the IoT Security Lifecycle. [9 Marks]

### 1. Introduction
The IoT Security Lifecycle is a systematic process used to protect an Internet of Things (IoT) system throughout its complete life. It covers security from the planning and implementation of devices to their operation, maintenance and final disposal.

An IoT system contains devices, sensors, communication networks, applications and cloud services. Security must be maintained at every stage because a weakness at any stage can affect the complete system.

### 2. Phases of the IoT Security Lifecycle
The major phases are:

1. Implementation and Integration
2. Operations and Maintenance
3. Disposal

### 3. Implementation and Integration
In this phase, security requirements are converted into actual system controls and integrated into the IoT environment.

**a) IoT Security CONOPS Document**
- CONOPS means Concept of Operations.
- It describes how the IoT system will operate and how security will be maintained.
- It defines security objectives, system requirements, user roles, responsibilities, threats and operational procedures.

**b) Network and Security Integration**
- IoT devices are connected securely with networks, gateways, servers and applications.
- Security controls such as authentication, encryption, firewalls, access control and network segmentation are integrated.
- Secure communication is established between devices and services.

**c) System Security Verification and Validation (V&V)**
- Verification checks whether the system has been developed according to specified security requirements.
- Validation checks whether the implemented system satisfies its intended security needs in the actual operating environment.
- Security testing, configuration reviews and functional testing are performed.

**d) Security Training**
- Administrators, operators and users are trained to follow secure procedures.
- Training includes password practices, device handling, incident reporting and safe use of IoT systems.

**e) Secure Configurations**
- Devices and services are configured securely before deployment.
- Default passwords and unnecessary services are removed or disabled.
- Only required ports, protocols and permissions are enabled.

### 4. Operations and Maintenance
In this phase, the deployed IoT system is continuously monitored and maintained to protect it from new threats.

**a) Managing Identities, Roles and Attributes**
- Unique identities are maintained for users and IoT devices.
- Roles and permissions are assigned according to responsibilities.
- Access rights are updated when users or devices change.

**b) Security Monitoring**
- Device activity, network traffic and system logs are continuously monitored.
- Suspicious activities and unauthorized access attempts are identified.
- Alerts are generated when security problems are detected.

**c) Penetration Testing**
- Authorized security testing is performed by simulating attacks.
- Vulnerabilities in devices, applications and networks are identified.
- Findings are documented and corrective measures are applied.

**d) Compliance Monitoring**
- The system is checked against applicable security policies, standards and regulations.
- Audits are conducted to identify gaps.
- Corrective actions are taken to maintain compliance.

**e) Asset and Configuration Management**
- An inventory of devices, software, firmware and network components is maintained.
- Configuration changes are recorded and controlled.
- Unauthorized or outdated assets are identified.

**f) Incident Management**
- Security incidents such as malware infection, data leakage or unauthorized access are identified and handled.
- The process includes analysis, containment, eradication, recovery and documentation.

**g) Forensics**
- Digital evidence such as logs, timestamps and device records is collected and preserved.
- Evidence is analyzed to understand the cause and impact of an incident.
- Findings help in investigation and prevention of future incidents.

### 5. Disposal
When an IoT device or system reaches the end of its useful life, it must be removed securely.

- **Secure device disposal:** Devices are safely removed from service, transferred, reused or recycled.
- **Zeroization:** Sensitive information such as cryptographic keys and credentials is securely erased from device memory.
- **Data purging:** Stored data is securely removed so that it cannot be recovered by unauthorized persons.
- **Inventory control:** Device records are updated to show that the asset has been retired or disposed of.
- **Data archiving and records management:** Required records are retained securely according to retention and legal requirements.

### 6. Diagram of IoT Security Lifecycle

```text
       IoT Security Lifecycle
                 |
     +-----------+------------+
     |           |            |
Implementation  Operations   Disposal
& Integration   & Maintenance
     |           |            |
     |           |            +-- Secure device disposal
     |           |            +-- Zeroization
     |           |            +-- Data purging
     |           |            +-- Inventory control
     |           |
     |           +-- Identity and access management
     |           +-- Security monitoring
     |           +-- Penetration testing
     |           +-- Compliance monitoring
     |           +-- Asset/configuration management
     |           +-- Incident management and forensics
     |
     +-- CONOPS document
     +-- Network/security integration
     +-- Security V&V
     +-- Security training
     +-- Secure configuration
```

### 7. Importance of IoT Security Lifecycle
- Provides security throughout the complete life of an IoT system.
- Protects devices, networks and sensitive information.
- Reduces vulnerabilities and security risks.
- Supports continuous monitoring and timely incident response.
- Ensures secure retirement and disposal of devices.

### 8. Conclusion
The IoT Security Lifecycle provides a complete approach to IoT protection. By implementing security during integration, maintaining it during operation and disposing of devices securely, organizations can reduce risks and protect IoT assets throughout their lifetime.

**Quick Revision:** Implementation and Integration → Operations and Maintenance → Disposal.

---

## Q2. Explain the IoT Security CONOPS Document and Network and Security Integration. [8 Marks]

### 1. Introduction
IoT systems consist of connected devices, networks, applications and services. A proper security plan is required to define how the system will operate securely.

A **CONOPS (Concept of Operations) document** explains the intended operation of an IoT system, including its security objectives, responsibilities and procedures. **Network and Security Integration** is the process of connecting IoT components with suitable network architecture and security controls.

### 2. IoT Security CONOPS Document
A Security CONOPS document describes how security will be planned, implemented and maintained during the operation of an IoT system.

It provides a common understanding of the system among developers, administrators, operators and security teams.

### 3. Main Elements of a Security CONOPS Document

**1. System Overview**
- Describes the purpose and scope of the IoT system.
- Identifies devices, sensors, gateways, networks, applications and cloud services.
- Explains how the components communicate.

**2. Security Objectives**
- Defines the security goals of the system.
- Common objectives include confidentiality, integrity, availability, authentication and privacy.
- Ensures that system data and services are protected.

**3. Threat and Risk Identification**
- Identifies possible threats such as unauthorized access, device tampering, malware and data leakage.
- Evaluates the possible impact of these threats.
- Helps select suitable security controls.

**4. Security Requirements**
- Defines required security measures for devices, communication and applications.
- Includes encryption, authentication, access control, secure updates and monitoring.
- Requirements guide system implementation and testing.

**5. Roles and Responsibilities**
- Defines responsibilities of administrators, operators, users and security teams.
- Specifies who can configure devices, access data and respond to incidents.
- Reduces confusion during normal operation and emergencies.

**6. Operational Procedures**
- Describes secure device installation, configuration, monitoring, maintenance and incident handling.
- Defines procedures for backup, recovery and device retirement.

**7. Risk Management**
- Describes how security risks will be assessed, prioritized and treated.
- Specifies preventive and corrective measures.
- The document may be updated when system requirements or threats change.

### 4. Network and Security Integration
Network and Security Integration means securely connecting IoT devices and services while applying security controls to protect communication and resources.

The following activities are involved:

**1. Secure Network Architecture**
- Design a network architecture suitable for IoT devices and services.
- Separate critical devices and services using network segmentation where required.
- Avoid unnecessary exposure of devices to public networks.

**2. Device Authentication**
- Verify the identity of each device before allowing it to communicate.
- Use secure credentials, certificates or keys.
- Prevent unknown devices from joining the network.

**3. Data Encryption**
- Encrypt sensitive information during communication.
- Use secure communication protocols such as TLS or DTLS where appropriate.
- Encryption helps prevent unauthorized reading of transmitted data.

**4. Access Control**
- Grant users and devices only the permissions required for their tasks.
- Apply role-based or attribute-based access policies where suitable.
- Block unauthorized access to devices and services.

**5. Firewalls and Network Protection**
- Use firewalls and filtering rules to control incoming and outgoing traffic.
- Disable unnecessary ports and services.
- Apply secure gateway configurations.

**6. Security Monitoring**
- Monitor network traffic, device activity and logs.
- Detect unusual communication patterns and suspicious access.
- Generate alerts for possible security incidents.

### 5. Diagram

```text
       IoT Security CONOPS
                |
       Defines security plan
                |
     +----------+-----------+
     |          |           |
  Objectives  Roles       Procedures
     |          |           |
     +----------+-----------+
                |
     Network and Security Integration
                |
       +--------+---------+
       |        |         |
   Device    Encryption  Access
   Identity  & Secure    Control
             Protocols
       |        |         |
       +--------+---------+
                |
       Secure IoT Operation
```

### 6. Importance
- Provides a clear security plan for the IoT system.
- Defines responsibilities and operational procedures.
- Helps identify threats and security requirements early.
- Ensures that network components and security controls work together.
- Reduces unauthorized access and communication risks.

### 7. Conclusion
The Security CONOPS document defines how an IoT system should operate securely, while Network and Security Integration implements the required protections in the actual environment. Both are essential for building and operating a secure IoT system.

**Quick Revision:** CONOPS = security plan and operational concept; Integration = secure connection of devices, networks and controls.

---

## Q3. Explain Data Purging in IoT Security. [8–9 Marks]

### 1. Introduction
IoT devices collect and store large amounts of information such as sensor readings, user details, location data and authentication information. When this data is no longer required, it must be removed securely.

**Data Purging** is the process of permanently removing unwanted, outdated or sensitive data from storage so that it cannot be recovered or misused by unauthorized persons.

It is especially important when an IoT device is reused, transferred, retired or disposed of.

### 2. Objectives of Data Purging
- Protect confidential and sensitive information.
- Prevent unauthorized recovery of deleted data.
- Reduce the risk of data leakage.
- Support privacy and regulatory requirements.
- Prepare devices and storage media for reuse or disposal.

### 3. Methods of Data Purging

**1. Data Overwriting**
- Existing data is replaced with new data or predefined patterns.
- This makes the original information difficult to recover.
- The method must be suitable for the storage technology.

**2. Cryptographic Erasure**
- Data is stored in encrypted form.
- The encryption key required to decrypt the data is securely destroyed.
- Without the key, the encrypted data becomes inaccessible.
- This method is useful when encryption has been correctly implemented and all relevant key copies are handled.

**3. Secure Erasure**
- A storage device's supported secure erase function is used to remove stored information.
- It is performed according to the storage device's capabilities.
- The result should be verified.

**4. Physical Destruction**
- Storage media is physically destroyed when secure erasure is not possible or the sensitivity of data requires it.
- Examples include approved shredding or destruction of storage components.
- It prevents further use of the destroyed media.

### 4. Data Purging Process

**Step 1: Identify Data**
- Identify the information stored in IoT devices, gateways, servers and storage media.
- Determine which data is sensitive, outdated or no longer required.

**Step 2: Classify Data**
- Classify data according to sensitivity and retention requirements.
- Identify data that must be retained for legal, operational or audit purposes.

**Step 3: Select Purging Method**
- Select overwriting, cryptographic erasure, secure erase or physical destruction.
- The method depends on data sensitivity and storage technology.

**Step 4: Perform Data Purging**
- Execute the selected method using an authorized procedure.
- Ensure that relevant copies, backups and keys are considered.

**Step 5: Verify Purging**
- Check whether the data has been removed or rendered inaccessible.
- Record the verification result.

**Step 6: Maintain Records**
- Document the device or media, method used, date and responsible person.
- Keep evidence of completion according to organizational policy.

### 5. Diagram

```text
       Data Purging Process
                |
          Identify Data
                |
          Classify Data
                |
       Select Purging Method
                |
      +---------+----------+
      |         |          |
  Overwrite  Crypto     Physical
             Erasure    Destruction
      |         |          |
      +---------+----------+
                |
         Verify Purging
                |
        Maintain Records
```

### 6. Importance of Data Purging in IoT
- IoT devices may contain personal, business and operational data.
- Secure purging prevents data from being recovered after device transfer or disposal.
- It reduces the impact of device theft or unauthorized access.
- It supports privacy, data protection and organizational security policies.
- It helps ensure that retired devices do not expose stored information.

### 7. Difference Between Deletion and Data Purging

| Data Deletion | Data Purging |
|---|---|
| Removes the normal reference to a file or record. | Securely removes data or makes it unrecoverable. |
| Data may remain in storage. | Uses a suitable secure removal method. |
| Recovery may be possible. | Recovery is intended to be prevented. |
| May be sufficient for ordinary use. | Used when sensitive data must be securely removed. |

### 8. Conclusion
Data purging is an important IoT security activity that ensures sensitive and unnecessary information is securely removed. Proper identification, method selection, execution, verification and record keeping help prevent data leakage and protect privacy.

**Quick Revision:** Identify → Classify → Select method → Purge → Verify → Record.

---

## Q4. Explain Incident Management and Compliance Monitoring in IoT Security. [8 Marks]

### 1. Introduction
IoT systems are exposed to threats such as unauthorized access, malware, data leakage, device tampering and network attacks. Organizations must detect and handle such events while ensuring that the system follows required security policies and standards.

**Incident Management** is the organized process of identifying, analyzing, responding to and recovering from security incidents.

**Compliance Monitoring** is the continuous checking of an IoT system to ensure that security controls and activities follow applicable policies, standards and regulatory requirements.

### 2. Incident Management
Incident management helps an organization reduce the impact of security incidents and restore normal system operation.

### 3. Stages of Incident Management

**1. Identification**
- Monitor IoT devices, networks and applications to detect unusual activities.
- Identify events such as repeated failed logins, malware infection or unexpected data transfer.
- Report and register suspected incidents.

**2. Analysis**
- Investigate the incident to understand its nature, source and impact.
- Examine device logs, network traffic and system alerts.
- Determine affected devices, accounts and data.

**3. Containment**
- Limit the spread and impact of the incident.
- Isolate affected devices or network segments.
- Disable compromised accounts or block suspicious communication when required.

**4. Eradication**
- Remove malware, malicious files or unauthorized access mechanisms.
- Fix vulnerabilities and change compromised credentials.
- Apply required patches and configuration corrections.

**5. Recovery**
- Restore affected devices and services to normal operation.
- Recover data from trusted backups when necessary.
- Monitor the system carefully to confirm that the threat has been removed.

**6. Documentation and Review**
- Record the incident, actions taken, impact and recovery details.
- Identify lessons learned.
- Improve security controls to prevent similar incidents.

### 4. Compliance Monitoring
Compliance monitoring ensures that an IoT system follows defined security requirements throughout its operation.

### 5. Activities in Compliance Monitoring

**1. Identify Compliance Requirements**
- Identify applicable organizational policies, standards and legal requirements.
- Define the security controls that must be followed.

**2. Monitor Security Controls**
- Check whether authentication, encryption, access control and logging are properly implemented.
- Review device configurations and security settings.

**3. Conduct Audits and Assessments**
- Perform periodic security audits and compliance assessments.
- Examine records, configurations and operational procedures.
- Verify whether required controls are working.

**4. Identify Compliance Gaps**
- Compare actual system practices with required controls.
- Identify missing, weak or incorrectly configured security measures.

**5. Corrective Actions**
- Fix identified gaps by updating configurations, policies or procedures.
- Assign responsibility and track completion.

**6. Reporting and Documentation**
- Prepare compliance reports and maintain audit records.
- Record findings, corrective actions and assessment results.

### 6. Diagram

```text
       Incident Management
                |
          Identification
                |
             Analysis
                |
            Containment
                |
            Eradication
                |
             Recovery
                |
       Documentation/Review


       Compliance Monitoring
                |
      Identify Requirements
                |
       Monitor Security Controls
                |
        Audit and Assessment
                |
       Identify Compliance Gaps
                |
        Corrective Actions
                |
       Reporting and Records
```

### 7. Importance
- Reduces the damage caused by security incidents.
- Helps restore IoT services safely.
- Ensures that security policies and standards are followed.
- Identifies weaknesses before they become serious problems.
- Maintains accountability through reports and audit records.

### 8. Conclusion
Incident Management helps an organization respond effectively to security incidents, while Compliance Monitoring ensures that security requirements are continuously followed. Both activities are necessary for reliable and secure IoT operations.

**Quick Revision:** Incident Management = Identify, Analyze, Contain, Eradicate, Recover, Review. Compliance Monitoring = Requirements, Monitoring, Audit, Gap Identification, Correction, Reporting.

---

## Q5. Explain Security Monitoring and Penetration Testing in IoT. [8 Marks]

### 1. Introduction
IoT systems contain many connected devices and communication channels. Continuous security checking is required to identify suspicious activities and discover vulnerabilities.

**Security Monitoring** is the continuous observation and analysis of IoT devices, networks and applications to detect security threats.

**Penetration Testing** is an authorized security assessment in which controlled attack techniques are used to identify and evaluate vulnerabilities in an IoT system.

### 2. Security Monitoring
Security monitoring helps detect threats and unusual activities while the IoT system is operating.

### 3. Activities in Security Monitoring

**1. Device Monitoring**
- Monitor the status and behavior of IoT devices.
- Identify unexpected restarts, configuration changes or unusual resource usage.
- Detect devices that behave differently from normal operation.

**2. Network Monitoring**
- Observe network traffic between devices, gateways and servers.
- Identify unusual communication patterns and unexpected connections.
- Detect suspicious data transfers.

**3. Log Collection**
- Collect logs from devices, gateways, applications and servers.
- Logs may contain login attempts, configuration changes and security events.
- Centralized logs help in investigation.

**4. Threat Detection**
- Analyze logs and network events to identify suspicious behavior.
- Detect repeated failed login attempts, unauthorized access and malware indicators.
- Use security tools and defined rules to identify possible threats.

**5. Alerts and Reporting**
- Generate alerts when suspicious activity is detected.
- Notify administrators or security teams.
- Maintain reports for investigation and future improvement.

**6. Continuous Review**
- Review monitoring results regularly.
- Update detection rules and monitoring procedures as threats change.
- Take corrective action when required.

### 4. Penetration Testing
Penetration testing is a controlled and authorized attempt to identify security weaknesses by simulating realistic attacks. It helps determine whether an attacker could exploit vulnerabilities.

### 5. Steps in Penetration Testing

**1. Planning and Authorization**
- Define the purpose, scope and systems to be tested.
- Obtain written permission before testing.
- Specify testing boundaries and safety conditions.

**2. Information Gathering**
- Collect information about IoT devices, network architecture, services and applications.
- Identify exposed interfaces and communication paths.

**3. Vulnerability Identification**
- Examine devices, software, firmware and network services for weaknesses.
- Identify weak passwords, outdated firmware and insecure configurations.

**4. Controlled Exploitation**
- Safely test whether identified vulnerabilities can be exploited.
- Avoid activities that may damage devices or interrupt essential services.
- Remain within the approved scope.

**5. Analysis and Reporting**
- Document discovered vulnerabilities and their possible impact.
- Assign risk levels and recommend corrective measures.
- Provide a report to the responsible organization.

**6. Retesting**
- Test the affected components again after fixes are applied.
- Confirm whether the vulnerabilities have been resolved.

### 6. Diagram

```text
       Security Monitoring
                |
       Collect Device/Network Logs
                |
        Analyze Events and Traffic
                |
        Detect Suspicious Activity
                |
          Generate Alerts
                |
       Investigate and Respond


        Penetration Testing
                |
       Planning and Permission
                |
        Information Gathering
                |
       Vulnerability Identification
                |
        Controlled Exploitation
                |
       Report and Recommendations
                |
              Retesting
```

### 7. Difference Between Security Monitoring and Penetration Testing

| Security Monitoring | Penetration Testing |
|---|---|
| Continuous observation of system activities. | Periodic authorized security assessment. |
| Detects suspicious activities and possible attacks. | Identifies and evaluates exploitable vulnerabilities. |
| Uses logs, alerts and traffic analysis. | Uses controlled testing techniques. |
| Mainly supports ongoing detection. | Mainly assesses security weaknesses. |
| Usually operates continuously. | Conducted at planned intervals or after major changes. |

### 8. Importance
- Helps identify security threats and vulnerabilities.
- Reduces the possibility of unauthorized access.
- Supports incident detection and response.
- Improves device, network and application security.
- Helps verify whether security controls are effective.

### 9. Conclusion
Security Monitoring continuously observes IoT environments to detect suspicious activities, whereas Penetration Testing evaluates system security through authorized simulated attacks. Both techniques help improve the overall security of IoT systems.

**Quick Revision:** Monitoring = continuous observation and detection. Penetration Testing = authorized simulated attack to find vulnerabilities.

---

## Q6. Explain Secure Device Disposal and Zeroization in IoT. [9 Marks]

### 1. Introduction
IoT devices store sensitive information such as user details, configuration data, passwords, cryptographic keys and communication records. When a device reaches the end of its useful life, it must be removed securely to prevent information leakage.

**Secure Device Disposal** is the process of safely removing an IoT device from service, reuse or operation while protecting the information stored in it.

**Zeroization** is the process of securely erasing sensitive information, especially cryptographic keys and credentials, from a device's memory so that the information cannot be recovered through normal means.

### 2. Need for Secure Device Disposal
- IoT devices may contain confidential user and organizational data.
- Retired devices may be reused, sold, recycled or transferred.
- Improper disposal can expose stored information.
- Old credentials and keys may allow unauthorized access.
- Secure disposal reduces security and privacy risks.

### 3. Zeroization
Zeroization focuses on removing sensitive security material from device memory.

It may remove:
- Cryptographic keys.
- Passwords and authentication credentials.
- Certificates and private key material.
- Sensitive configuration information.
- Other protected data stored in volatile or non-volatile memory.

### 4. Steps in Secure Device Disposal

**1. Identify the Device**
- Identify the IoT device that is to be retired or disposed of.
- Check its asset number, owner, location and stored information.
- Confirm that the device is approved for retirement.

**2. Backup Required Data**
- Identify data and records that must be retained.
- Transfer required information to approved secure storage.
- Verify that the backup is complete before erasing the device.

**3. Remove Device Access**
- Disconnect the device from the network.
- Revoke device certificates, tokens and credentials.
- Remove the device from management platforms and access lists.

**4. Perform Data Purging**
- Securely erase stored data using a method appropriate for the storage technology.
- Consider all relevant storage locations and copies.
- Verify the result where possible.

**5. Perform Zeroization**
- Securely erase cryptographic keys, passwords and other sensitive security material.
- Use the device's supported zeroization procedure or an approved method.
- Ensure that key copies and recovery material are handled appropriately.

**6. Physical Disposal or Recycling**
- Send the device for approved reuse, recycling or physical destruction.
- Follow organizational and environmental procedures.
- Use physical destruction when secure erasure is not possible or required by the data sensitivity.

**7. Update Inventory Records**
- Mark the device as retired or disposed of in the asset inventory.
- Record the date, method and responsible person.
- Maintain disposal evidence according to organizational policy.

### 5. Diagram

```text
       Secure Device Disposal
                 |
          Identify Device
                 |
        Backup Required Data
                 |
       Revoke Access/Credentials
                 |
          Data Purging
                 |
            Zeroization
                 |
      Reuse / Recycle / Destroy
                 |
        Update Inventory Records
```

### 6. Difference Between Secure Device Disposal and Zeroization

| Secure Device Disposal | Zeroization |
|---|---|
| Complete process of safely retiring or disposing of a device. | Specific process of securely erasing sensitive information. |
| Includes access revocation, data removal, physical handling and inventory updates. | Mainly focuses on keys, credentials and other sensitive data in memory. |
| Covers the device's end-of-life handling. | Is one security activity that may be performed during disposal. |
| May include reuse, recycling or destruction. | Does not itself physically dispose of the device. |

### 7. Importance
- Prevents sensitive information from being exposed.
- Protects cryptographic keys and credentials.
- Prevents retired devices from being used for unauthorized access.
- Supports secure reuse, recycling and disposal.
- Maintains accurate asset and inventory records.

### 8. Conclusion
Secure Device Disposal ensures that an IoT device is safely removed from service, while Zeroization securely removes sensitive security information from its memory. Both are important to prevent data leakage and protect the IoT environment at the end of a device's lifecycle.

**Quick Revision:** Identify → Backup → Revoke access → Purge data → Zeroize keys → Dispose securely → Update inventory.

---

## Q7. Explain Data Archiving and Records Management in IoT Security. [8 Marks]

### 1. Introduction
IoT systems generate large amounts of data and operational records, such as sensor readings, device logs, configuration details, access records and security incident reports. Some information may not be required for daily operations but must be retained for future reference, auditing or legal purposes.

**Data Archiving** is the process of transferring important or less frequently used data to secure long-term storage for future reference.

**Records Management** is the systematic process of creating, organizing, storing, maintaining, retrieving and disposing of records throughout their lifecycle.

### 2. Data Archiving
Data archiving helps preserve important IoT information for a defined retention period.

### 3. Steps in Data Archiving

**1. Identify Data**
- Identify data that is no longer required for regular operations but must be retained.
- Examples include historical sensor data, audit logs and incident reports.

**2. Classify Data**
- Classify data according to sensitivity, importance and retention requirements.
- Identify information that contains confidential or personal details.

**3. Select Archive Storage**
- Select secure and reliable storage suitable for long-term retention.
- Apply encryption and access control to protect archived information.

**4. Transfer and Store Data**
- Transfer selected information to the archive repository.
- Verify that the data has been transferred correctly.
- Maintain suitable backup and recovery arrangements.

**5. Maintain and Retrieve Data**
- Preserve the integrity and readability of archived information.
- Maintain indexing and metadata so that data can be found when required.
- Allow access only to authorized persons.

**6. Retention and Disposal**
- Retain archived data for the required period.
- Securely dispose of information when its retention period ends and it is no longer required.

### 4. Records Management
Records management ensures that important information is properly maintained and available when needed.

### 5. Activities in Records Management

**1. Record Creation**
- Create records for important activities such as device registration, configuration changes and security events.
- Ensure that records contain accurate and relevant information.

**2. Classification and Organization**
- Organize records according to type, date, device, department or purpose.
- Use suitable naming and indexing methods.

**3. Secure Storage**
- Store records in protected repositories.
- Apply authentication, authorization, encryption and backup controls.

**4. Maintenance**
- Keep records accurate, complete and protected from unauthorized modification.
- Maintain appropriate version and change history where needed.

**5. Retrieval and Use**
- Provide authorized users with access to records when required.
- Support audits, troubleshooting, incident investigation and compliance checks.

**6. Retention and Disposal**
- Define how long records must be retained.
- Securely dispose of records after the approved retention period, subject to legal and policy requirements.

### 6. Diagram

```text
          IoT Data and Records
                  |
          Identify and Classify
                  |
          +-------+--------+
          |                |
      Data Archiving   Records Management
          |                |
      Secure Storage   Create and Organize
          |                |
      Maintain Data    Maintain Records
          |                |
      Retrieve Data    Retrieve Records
          |                |
      Retention/       Retention/
      Secure Disposal  Secure Disposal
```

### 7. Difference Between Data Archiving and Records Management

| Data Archiving | Records Management |
|---|---|
| Focuses on preserving selected data for long-term use. | Manages records throughout their complete lifecycle. |
| Mainly concerned with storage, preservation and retrieval. | Includes creation, classification, storage, maintenance and disposal. |
| Often deals with inactive or less frequently accessed data. | Covers active as well as inactive records. |
| Supports historical reference and long-term retention. | Supports accountability, audits, operations and compliance. |

### 8. Importance in IoT Security
- Preserves important historical and operational information.
- Supports incident investigation and digital forensics.
- Helps meet audit, legal and regulatory requirements.
- Protects records from unauthorized access or modification.
- Ensures that information can be retrieved when required.

### 9. Conclusion
Data Archiving preserves important IoT data for long-term reference, whereas Records Management controls records throughout their lifecycle. Both help maintain information integrity, support investigations and meet organizational and regulatory requirements.

**Quick Revision:** Archiving = long-term preservation of selected data. Records Management = complete lifecycle management of records.

---

## Q8. Explain the System Security Verification and Validation (V&V) Model for IoT. [9 Marks]

### 1. Introduction
IoT systems contain devices, firmware, communication networks, applications and cloud services. Security must be checked to ensure that the system has been developed correctly and that it satisfies its intended security requirements.

**System Security Verification and Validation (V&V)** is a process used to evaluate whether an IoT system meets its specified security requirements and fulfills its intended security needs.

- **Verification:** Checks whether the system is built according to the specified requirements.
- **Validation:** Checks whether the developed system meets the actual needs of users and the intended operating environment.

### 2. Security Verification
Verification determines whether the system and its components conform to the defined security specifications.

Activities include:

**1. Requirement Review**
- Check whether security requirements are complete, clear and testable.
- Confirm that requirements cover devices, communication, applications and data.

**2. Design Review**
- Examine the system architecture and security design.
- Check whether authentication, encryption and access control are properly planned.

**3. Code and Configuration Inspection**
- Review source code, firmware and system configurations.
- Identify insecure coding practices, default credentials and unnecessary services.

**4. Security Testing**
- Test whether implemented controls work according to specifications.
- Check authentication, authorization, encryption and secure communication.

**5. Verification of Results**
- Compare test results with the defined requirements.
- Record defects and ensure that required corrections are made.

### 3. Security Validation
Validation determines whether the complete IoT system provides the required level of security in its intended operating environment.

Activities include:

**1. Functional Security Testing**
- Check whether security functions operate correctly during actual system use.
- Verify that only authorized users and devices can access protected resources.

**2. Environment Testing**
- Test the system in conditions similar to its intended deployment.
- Consider network conditions, device limitations and interactions with external services.

**3. Vulnerability and Penetration Assessment**
- Assess whether the deployed system contains weaknesses that could be exploited.
- Perform authorized security tests within an approved scope.

**4. Performance and Reliability Testing**
- Check whether security controls work without making the IoT system unusable.
- Evaluate the effect of security mechanisms on device and network performance.

**5. User and Operational Acceptance**
- Confirm that the system meets operational security needs.
- Ensure that administrators and users can follow the required security procedures.

### 4. Difference Between Verification and Validation

| Verification | Validation |
|---|---|
| Checks whether the system is built according to specifications. | Checks whether the system meets actual user and operational needs. |
| Focuses on requirements, design, code and implementation. | Focuses on the complete system in its intended environment. |
| Uses reviews, inspections and requirement-based testing. | Uses functional, environment, security and acceptance testing. |
| Asks: “Are we building the system right?” | Asks: “Are we building the right system?” |

### 5. V&V Model / Process

```text
       Security Requirements
                 |
          Design Review
                 |
       Implementation Review
                 |
        Security Verification
                 |
        Integrated IoT System
                 |
         Security Validation
                 |
       Results and Defect Review
                 |
       Corrective Actions/Retest
                 |
       Security Acceptance
```

### 6. Importance of V&V in IoT
- Ensures that security requirements are correctly implemented.
- Identifies defects and vulnerabilities before deployment.
- Checks whether the system is suitable for its actual environment.
- Improves reliability and confidence in IoT devices and services.
- Helps reduce the risk of security failures after deployment.

### 7. Conclusion
System Security Verification and Validation are complementary activities in the IoT Security Lifecycle. Verification checks conformance to security specifications, while Validation checks whether the system satisfies real operational security needs. Together, they help ensure that the IoT system is secure and fit for use.

**Quick Revision:** Verification = “Are we building the system right?” Validation = “Are we building the right system?”

---

## Unit III – Coverage Checklist

| Syllabus topic | Answer |
|---|---|
| Secure IoT system implementation lifecycle | Q1 |
| Implementation and integration | Q1 |
| IoT Security CONOPS document | Q2 |
| Network and security integration | Q2 |
| System security verification and validation | Q8 |
| Security training | Q1 |
| Secure configurations | Q1 |
| Managing identities, roles and attributes | Q1 |
| Security monitoring | Q5 |
| Penetration testing | Q5 |
| Compliance monitoring | Q4 |
| Asset and configuration management | Q1 |
| Incident management | Q4 |
| Forensics | Q1 |
| Secure device disposal and zeroization | Q6 |
| Data purging | Q3 |
| Inventory control | Q6 |
| Data archiving and records management | Q7 |

**Unit III preparation note:** These answers cover the Unit III topics supplied for this preparation. Question frequency and priority should be consulted alongside the separate PYQ analysis; frequency does not guarantee appearance in a future examination.
