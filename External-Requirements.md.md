### 2.3. External Requirements

External Requirements define the system's interactions with external entities, including regulatory compliance, third-party dependencies, and service level agreements.

#### NFR-EXT-01: Regulatory Compliance

The system shall comply with all applicable laws, regulations, and industry standards relevant to its operation and the data it processes. Bidders should identify relevant regulations and describe their approach to ensuring compliance.

**Aspects:** Data Privacy, Industry Standards, Accessibility Standards.

*   **Data Privacy:** The system shall comply with the General Data Protection Regulation (GDPR) and other relevant data privacy laws (e.g., CCPA), ensuring data minimization, purpose limitation, and data subject rights.
*   **Industry Standards:** The system shall adhere to relevant industry standards (e.g., PCI DSS for payment processing, HIPAA for healthcare data) as applicable.
*   **Accessibility Standards:** The system shall comply with Web Content Accessibility Guidelines (WCAG) 2.1 Level AA, ensuring accessibility for users with disabilities.
*   **Data Sovereignty:** All [x] data, including production data, backups, disaster recovery sites, and associated metadata, shall be exclusively stored and processed within  [accredited national] data centers located within the geographical boundaries of [Country Name]. Data shall not be transferred, accessed, or processed outside of [Country Name] without explicit written consent from the procuring authority.

#### NFR-EXT-02: Legal and Contractual Requirements

The system shall comply with all legal and contractual obligations, including licensing agreements, intellectual property rights, and contractual terms with third-party vendors. Bidders should describe their approach to managing legal and contractual risks.

**Aspects:** Licensing, Intellectual Property, Contractual Obligations.

*   **Licensing:** All third-party software components used in the system shall be properly licensed, with clear documentation of license types (e.g., MIT, Apache, GPL) and compliance with their terms.
*   **Intellectual Property:** The procuring authority shall retain full intellectual property rights over all custom-developed software and configurations. The supplier shall indemnify the procuring authority against any claims of intellectual property infringement.
*   **Contractual Obligations:** The system shall meet all contractual obligations outlined in the master service agreement and any associated statements of work.

#### NFR-EXT-03: Environmental Sustainability

The system shall be designed and operated with a strong emphasis on environmental sustainability and energy efficiency. The system shall operate efficiently within specified environmental conditions and adhere to relevant environmental regulations. Bidders should describe their approach to energy efficiency and environmental sustainability.

**Aspects:** Energy Efficiency, Environmental Regulations.

*   **Environmental Regulations:** The system's operation and disposal shall comply with all applicable environmental regulations (e.g., RoHS, WEEE).
*   **Green Data Centers:** Utilization of data centers with a Power Usage Effectiveness (PUE) rating of [1.2 or lower], ideally powered by [100]% renewable energy sources.
*   **Energy-Efficient Coding:** Implementation of energy-efficient coding practices and algorithms to minimize computational overhead.
*   **Resource Optimization:** Optimization of resource utilization through dynamic scaling and serverless architectures where appropriate.
*   **Carbon Footprint Reporting:** Provision of regular reports on the system's carbon footprint and energy consumption.


#### NFR-EXT-04: Third-Party Dependencies

The supplier shall identify and manage all third-party dependencies, including software libraries, APIs, and external services, ensuring their reliability, security, and compatibility. Bidders should describe their approach to third-party risk management. All third-party software components shall be regularly updated to their latest stable and secure versions. A software bill of materials (SBOM) shall be provided and maintained.

**Aspects:** Third-Party Software, External APIs, Cloud Services.
*   **Component Name and Version:** Precise identification of each third-party component.
*   **License Type:** The specific license under which each component is distributed (e.g., MIT, Apache 2.0, GPL, commercial).
*   **Purpose and Justification:** A brief explanation of why each component is necessary and its role in the system.
*   **Security Vulnerability Status:** Confirmation that each component is free from known critical or high-severity security vulnerabilities, based on a recent scan using industry-standard tools (e.g., OWASP Dependency-Check, Snyk).
*   **Support and Maintenance Status:** Information on the availability of ongoing support, maintenance, and security updates for each component.
*   **External APIs:** Reliance on external APIs shall be minimized where possible. For necessary external APIs, robust error handling, retry mechanisms, and fallback strategies shall be implemented.
*   **Cloud Services:** If cloud services are utilized, they shall adhere to industry best practices for security, reliability, and data privacy. Cloud service provider certifications (e.g., ISO 27001, SOC 2) shall be provided.

The procuring authority reserves the right to approve or reject the use of any third-party component based on licensing terms, security posture, support availability, or strategic considerations. The supplier shall be responsible for obtaining all necessary licenses and ensuring compliance with their terms.

#### NFR-EXT-05: Open-Source Software Compliance

For all open-source components, the supplier shall ensure full compliance with their respective licenses, including any obligations related to attribution, source code disclosure, or derivative works. The supplier shall provide a complete list of all open-source licenses and ensure that the system"s deployment and operation do not violate any open-source licensing terms.

#### NFR-EXT-06: Open-Source Software Compliance Reporting Patent and Copyright

Notification of Infringement:
The supplier shall promptly notify the procuring authority in writing of any actual or alleged infringement of patents, copyrights, trademarks, or other intellectual property rights related to the system or its components. This notification shall include all relevant details of the alleged infringement, including the nature of the claim, the parties involved, and any actions taken or proposed by the supplier.

Indemnification:
The supplier shall indemnify, defend, and hold harmless the procuring authority from and against any and all claims, liabilities, damages, costs, and expenses (including reasonable attorneys' fees) arising from any actual or alleged infringement of any patent, copyright, trademark, trade secret, or other intellectual property right by the system or its components, provided that such infringement is not caused by the procuring authority's unauthorized modification or use of the system. The procuring authority shall provide the supplier with prompt notice of any such claim and reasonable assistance in its defense.



#### NFR-EXT-07: Service Level Agreements (SLAs)

Detailed Service Level Agreements (SLAs) will be agreed upon, specifying key performance indicators (KPIs) such as uptime, response times, resolution times, and availability of support personnel/channels. These SLAs will be legally binding and include provisions for penalties in case of non-compliance.

#### NFR-EXT-08: Future Compatibility

The system shall be designed to be compatible with future versions of operating systems, browsers, and other relevant technologies, ensuring long-term usability and reducing the need for costly re-development. Bidders should describe their strategy for future compatibility.

**Aspects:** Device Compatibility, Operating System Compatibility, Browser Compatibility, Technology Stack Evolution.

*   **System Compatibility:** The system shall be compatible with the latest stable versions of major device, and operating systems (e.g., Windows, macOS, Linux distributions) for at least five years from the date of deployment.
*   **Browser Compatibility:** The web-based components of the system shall be compatible with the latest two major versions of leading web browsers (e.g., Chrome, Firefox, Edge, Safari).
*   **Technology Stack Evolution:** The chosen technology stack shall have a clear roadmap for future evolution and be actively supported by its community or vendor.