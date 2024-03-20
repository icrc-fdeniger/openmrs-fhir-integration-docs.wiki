List of Functional and Nonfunctional Requirements:

# Application main requirements
## Main feature
The Android application will feature the ability to connect to an OpenMRS Server, allowing end-users to initially download a list of patients. This enables them to modify patient records and complete forms even when offline. Subsequently, users can synchronize these modifications with the OpenMRS Server once connectivity is restored.

## List of Detailed Features

1. Enhanced Audit Trail: Comprehensive logging of user actions for security and auditing purposes.
1. Configurable Patient Data Limit: Ability to customize the maximum number of downloaded patient records.
1. Secure Data Wipe: Capability to securely wipe data from the Android App for enhanced security.
1. Controlled Server Access: Option to restrict server access for the Android App, even with correct credentials.
1. Encrypted FHIR Database: Implementation of encryption for the FHIR Database on Android to safeguard patient data.
1. Seamless Extensibility: Effortless integration for other organizations, facilitating white-label application functionality.
1. Debugging Support: Provision for connecting to Android hardware for debugging purposes in case of synchronization errors.
1. Automated Docker-based Installation: Fully documented and automated installation process using Docker for OpenMRS/Keycloak setup.
1. Demo Setup with Temporary Data: Deployment of a demonstration environment with temporary data, refreshed nightly for testing purposes.
1. Server-Side Module Enhancements: Improvement of OpenMRS FHIR Module to enable server-side definition and synchronization of forms within the Android App.


# MVPs
## MVP 1
A user will:
* Development based on https://github.com/google/fhir-app-examples/tree/main/demo
* Authenticate into the application using a Single Sign-On (SSO) service such as Keycloak or Azure AD (via OIDC).
* Have the capability to synchronize (download) a roster of patients within the Android application.
  * The roster shall be generated based on a predefined query (e.g., all patients residing in a specified district/village).
  * The number of patients in the roster shall be restricted to a maximum of 100.
* Have the capability to synchronize (download) a roster of OpenMRS locations to be used while creating users.
* While in offline mode, be empowered to create a new patient or modify an existing patient's information.
* Before creating a patient, the end-user has to choose a location
* Upon returning to the office, synchronize the patient data with the corresponding instance of OpenMRS.

## MVP 2
* While offline, the user can initiate a patient visit and complete associated forms.
* Enhancement of the OpenMRS FHIR Module is required to enable server-side definition and synchronization of forms within the Android App.
* The user has the capability to choose a predefined list within OpenMRS for patient synchronization.
* Audit of all actions performed from the Android Application into the OpenMRS Database should be activated investigated for technical feasibility.

## MVP 3
* Enhance the Audit feature to its full capability.
* Enable seamless extension of the application by other organizations.
* Prepare the application for distribution across multiple platforms including the Android Store and Enterprise Store.
* Implement a secure mechanism for enterprises to wipe data from the Android App.
* **To be defined**: do we need to create an application per center with hard-coded server URLs or could we let end-user choose enter server URLs ?


# Security Notes
* Encryption must be applied to the FHIR Database on Android.
* The number of downloaded patients must be restricted, with the ability to configure this limit.
* Implement functionality to wipe data from an Android App and/or restrict server access for the Android App, even with correct credentials.

# Audit / Debug Notes
* All actions must be logged for security and debugging purposes.
* Additionally, a solution should be provided to enable connection to Android hardware for debugging purposes in the event of synchronization errors.

# OpenSource and Collaboration
* The application should offer easy extensibility for other organizations, allowing it to function as a white-label application.

# Developer Experience (DevEx)
* Requirements for ICRC Mentors
* let Developer perform essential tasks needed to implement a change easily.

To develop this application, contributor would need to:
* Set up OpenMRS and a MySQL database.
* Ensure OpenMRS installation includes activation of the Datafilter and OAuth2 modules.
* Install Keycloak and configure it as an OIDC provider for OpenMRS.
* Setup Android Development and connect Android Application to Keycloak/OpenMRS

These steps are error prone and can be long and specially for OpenMRS, Keycloak setup:
* The first solution is to offer a fully documented and automated installation using Docker for OpenMRS/Keycloak, as demonstrated in the repository: https://github.com/google/fhir-app-examples/tree/main/demo
* Another approach is to deploy a demo server with temporary data similar to the process used for dev3.openmrs.org, where data is cleared nightly.

