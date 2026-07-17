# Abnormal File Vault – Requirements

> This document is the authoritative source of requirements.  
> Any behavior, feature, or design not explicitly specified here is considered out of scope.

---

## 1. Functional Requirements

### 1.1 Core Functionality
- **File Hosting**: The system shall function as a file hosting application.
- **Project Extension**: The application shall extend the functionality of the provided starter project to implement new features.

### 1.2 Feature 1: File Deduplication System
- **Duplicate Detection**: The system shall identify duplicate files during the upload process.
- **Reference Storage**: Instead of saving duplicate files, the system shall store references to existing files.
- **Savings Visualization**: The system shall provide a mechanism to track and display storage savings.

### 1.3 Feature 2: Search & Filtering System
- **Filename Search**: Users shall be able to search for stored files by filename.
- **Filtering**: Users shall be able to filter files based on the following attributes:
  - File type
  - Size range
  - Upload date
- **Multi-Filter Support**: The system shall allow multiple filters to be applied simultaneously.

---

## 2. Non-Functional Requirements

### 2.1 Performance & Scalability
- **Search Optimization**: Search performance shall be optimized to handle large datasets.
- **Query Optimization**: The system shall optimize queries and indexing for efficient file searches.
- **Scalability**: The system shall be capable of handling large datasets efficiently to ensure seamless operations as it scales.
- **Storage Efficiency**: The application shall be designed to optimize storage efficiency.

### 2.2 Code Quality & Maintainability
- **Best Practices**: The implementation shall follow best practices for code organization and maintainability.
- **Clean Code**: The implementation shall emphasize clean, readable code.
- **Performance Practices**: The implementation shall follow best practices for performance.

### 2.3 Usability
- **Structure**: The file system shall be well-structured to enhance usability.

---

## 3. Technical Constraints

### 3.1 Technology Stack
- **Frontend**: React
- **Backend**: Django / Django REST Framework (DRF)
- **Database**: SQLite
- **Containerization**: Docker

### 3.2 Development Environment
- **Starter Project**: Development shall utilize the provided starter project (distributed as a ZIP file) containing the base structure for the frontend and backend.
- **Setup**: Setup shall follow the instructions provided in the starter project’s `README.md`.

---

## 4. Explicitly Unspecified / Open Questions
- **Authentication & Authorization**: Requirements regarding user login, roles, or permissions are UNSPECIFIED.
- **File Constraints**: Maximum file size limits, allowed file extensions, or bandwidth limits are UNSPECIFIED.
- **Deduplication Scope**: It is UNSPECIFIED whether deduplication applies globally across all users or is isolated per user session.
- **UI/UX Design**: Specific interface layouts, branding, or design systems are UNSPECIFIED beyond the general requirement for a well-structured system.
- **Error Handling**: Specific behaviors for failed uploads or system errors are UNSPECIFIED.
- **Testing**: Requirements for unit, integration, or end-to-end tests are UNSPECIFIED.
- **Deployment Targets**: Production deployment environments beyond the local Docker container are UNSPECIFIED.

---

## 5. Glossary of Terms Used in the Document
- **Abnormal File Vault**: A file hosting application designed to optimize storage efficiency and enhance file retrieval.
- **Deduplication**: A process to optimize storage efficiency by detecting and handling duplicate file uploads.
- **Starter Project**: A provided ZIP file containing the base structure for the frontend and backend.
- **References**: The mechanism used to link to existing files rather than saving duplicates.
