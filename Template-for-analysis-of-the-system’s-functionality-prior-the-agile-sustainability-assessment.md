# **Title: Preliminary Evaluation Template for Connected Health Application (CHA)**

## **1. General Application Information:**
* Application Name:
* Version:
* Brief Description:
* Primary Purpose:
* Supported Platform(s): (e.g., iOS, Android, Web)
* Developer(s):
* Evaluation Date:

## **2. System Functionality:**
* Medical Data Storage:
* Data Types Stored: (Detailed list, e.g., demographics, medical history, test results, images, etc.)
* Storage Location: (Local, Cloud, Hybrid - specify details)
* Encryption Methods: (At rest, in transit - specify algorithms and protocols)
* Retention and Deletion Policies: (Describe data lifecycle and secure deletion processes)
* Credentials and Authentication:
* Credential Types: (Username/Password, Biometrics, Multi-Factor Authentication - specify details)
* Password Management: (Complexity policies, expiration, recovery - specify details)
* Access Control: (User roles and permissions - specify details)
* Access Auditing: (Event logging, review frequency - specify details)
* User Communication:
* Communication Channels: (Internal messaging, forums, social networks - specify details)
* Communication Security: (Encryption, protocols - specify details)
* Contact Capabilities: (Direct, indirect, types of information shared - specify details)
* Control Mechanisms: (Moderation, filters, reporting - specify details)
* Other Relevant Functionalities: (Add separate sections for each functionality, following the structure of the points above. For example, a section for "Health and Wellness Promotion," another for "Adaptability to Cultural Diversity," etc.)

## **3. Application Analysis:**
* For each functionality area, briefly evaluate how the system's functionality aligns (or not) with the goals of a sustainable CHA. Indicate whether the functionality supports, does not support, or partially supports sustainability. Justify the evaluation.

## **4. Additional Observations:**
* Any other relevant information about the system that may influence the sustainability assessment.

## **5. Preparation for the Checklist:**
* Based on this preliminary evaluation, identify the key areas that should be covered by the sustainability checklist. List the preliminary questions that could be included in the checklist.

## **Example of how to complete a section (Data Storage):**
* **Medical Data Storage:**
    1. Data Types Stored: Demographics, appointment history, blood test results.
    2. Storage Location: AWS cloud servers (EU-West-1 region).
    3. Encryption Methods: At-rest encryption with AES-256. In-transit encryption with TLS 1.3.
    4. Retention and Deletion Policies: Data is kept for 10 years and then securely deleted via a cryptographic erasure process.
    5. Analysis: The application partially supports sustainability goals. The encryption and policies are positive, but it is recommended to investigate compliance with specific medical data protection regulations (e.g., GDPR, HIPAA, etc.).