# AI-Need-Job

## 1. Introduction

---

### 1.1 Purpose

This project aims to enhance the job recruitment process by generating optimized CVs for candidates applying to specific job vacancies. The system leverages AI to refine and customize CVs based on job requirements, improving candidate-employer matching efficiency.

---

### 1.2 Scope

The scope of **AI-Need a Job** includes:

- **Product Name**: AI-Need a Job
- **Functionality**: The system generates new CVs tailored to job requirements and filters candidates based on job vacancies.
- **Application**:
  - Helps companies quickly filter and assess candidates.
  - Assists job seekers in refining their resumes to highlight relevant skills.
- **Goals & Benefits**:
  - Faster recruitment processes.
  - Improved candidate-job matching.
  - AI-powered filtering and personalization.

---

### 1.3 Product Overview


#### 1.3.1 Product Perspective

**AI-Need a Job** integrates with job recruitment platforms and operates under various constraints:

- **System Interfaces**: Interacts with job listing databases and HR management tools.
- **User Interfaces**: Web-based dashboard for employers and candidates.
- **Hardware Interfaces**: Cloud-based infrastructure for processing resumes.
- **Software Interfaces**: API connections with job boards and recruitment systems.
- **Communication Interfaces**: Uses AI-driven NLP models for resume analysis.
- **Memory & Operations**: Efficient storage and retrieval of candidate information.
- **Site Adaptation**: Customizable settings for different industries and job types.

#### 1.3.2 Product Functions

- AI-generated CV optimization.
- Intelligent candidate filtering based on job criteria.
- Integration with job listing platforms or extensions.
- User-friendly interface for both recruiters and job seekers.

#### 1.3.3 User Characteristics

The system is designed for:

- **Job Seekers**: Users with varying levels of experience and expertise.
- **Recruiters & HR Teams**: Professionals needing efficient hiring tools.
- **Companies**: Organizations looking to optimize hiring processes.

#### 1.3.4 Limitations

The product operates within the following constraints:

- **Regulatory Policies**: Compliance with GDPR and data privacy laws.
- **Hardware Limitations**: Cloud-based dependency.
- **Interfaces with Other Applications**: Requires integration with job portals.
- **Security Considerations**: Ensuring data encryption and safe storage.
- **Quality Requirements**: AI accuracy and resume relevance must be high.

---

### 1.4 Definitions

Below are key acronyms and definitions used in this document:

- **AI**: Artificial Intelligence.
- **CV**: Curriculum Vitae (Resume).
- **NLP**: Natural Language Processing.
- **HR**: Human Resources.
- **API**: Application Programming Interface. Interface that brings an external given functionality or data to the application.
- **TOS*: Terms Of Service.
- **AI-NeedJob**: "AI, I Need a Job". Our slogan.

---
## 2. References

external API:

[1]: OpenAI, OpenAI developer platform, https://platform.openai.com/docs/overview

Technologies and libraries:
These are the technologies that we are going to use but we have not started the project yet, so some of the technologies could change

- Django: https://docs.djangoproject.com/en/5.1/
- Bootstrap: https://getbootstrap.com/docs/5.3/getting-started/introduction/
- HTML: https://developer.mozilla.org/en-US/docs/Web/HTML
- CSS: https://developer.mozilla.org/en-US/docs/Web/CSS
- JavaScript: https://developer.mozilla.org/en-US/docs/Web/JavaScript

Privacy Rules and Regulations:

The project is committed to complying with data protection regulations, such as the GDPR, to ensure the security and privacy of user data. Personal data will be managed in accordance with applicable data protection laws in the EU and other countries.
General Data Protection Regulation (GDPR): https://gdpr.eu/

---
## 3. Specific requirements
### 3.1 External interfaces

Interface: Authentication Interface
- **Name of item**: Authentication Interface  
- **Description of purpose**: Allows users to sign up and log in to the platform using their credentials.  
- **Source of input or destination of output**: The user provides credentials through the web interface; the system verifies these against the user database.  
- **Valid range, accuracy, and/or tolerance**: The username must be an alphanumeric string between 3 and 20 characters; the password must be between 8 and 16 characters and follow security rules.  
- **Units of measure**: Not applicable (text).  
- **Timing**: Processed in real-time when the authentication form is submitted.  
- **Relationships to other inputs/outputs**: Related to the profile management interface and the user database.  
- **Screen formats/organization**: Text fields for username and password, submit/register buttons, error or success messages.  
- **Window formats/organization**: Part of the main application interface, accessible from the homepage or a modal pop-up window.  
- **Data formats**: Text and JSON for communication between frontend and backend.  
- **Command formats**: HTTP request with JSON payload for sign-up/log-in.  
- **End messages**: Success messages like "Login successful" or errors like "Invalid credentials."

---

Interface: CV Upload Interface
- **Name of item**: CV Upload Interface  
- **Description of purpose**: Allows users to upload their CV in a format that supports text extraction (PDF, TXT, DOCX).  
- **Source of input or destination of output**: Input from the user via the web interface; the file is processed and stored on the server for text extraction.  
- **Valid range, accuracy, and/or tolerance**: PDF, TXT, and DOCX files with a maximum size of 5MB.  
- **Units of measure**: File size in megabytes (MB).  
- **Timing**: Processed in real-time when the file is uploaded.  
- **Relationships to other inputs/outputs**: Related to the custom CV generation interface and user data storage.  
- **Screen formats/organization**: File upload button with a drag-and-drop area, along with a confirmation message after the upload.  
- **Window formats/organization**: Part of the user profile or CV creation section.  
- **Data formats**: PDF, DOCX, TXT for input; JSON for status communication with the server.  
- **Command formats**: HTTP POST request with attached files.  
- **End messages**: "CV uploaded successfully" or "Error uploading file."

---

Interface: Job Offer Interface
- **Name of item**: Job Offer Interface  
- **Description of purpose**: Allows users to create and post job offers by entering job specifications.  
- **Source of input or destination of output**: Input provided by the user; the job offer is posted to the platform and stored in the database.  
- **Valid range, accuracy, and/or tolerance**: Text fields for job details like title, description, requirements, and salary. Numerical fields (salary, experience) must be within logical ranges.  
- **Units of measure**: Text for descriptions; monetary units (salary).  
- **Timing**: Processed in real-time when the job offer is submitted.  
- **Relationships to other inputs/outputs**: Related to the CV creation interface and job search engine.  
- **Screen formats/organization**: Form with text fields and dropdowns for job specifications.  
- **Window formats/organization**: Part of the main interface, accessible from the employer dashboard.  
- **Data formats**: JSON for transmission to the backend; text for field input.  
- **Command formats**: HTTP POST request with JSON payload.  
- **End messages**: "Job offer created successfully" or "Error creating job offer."

---

Interface: CV Compatibility Evaluation Interface
- **Name of item**: CV Compatibility Evaluation Interface  
- **Description of purpose**: Evaluates the compatibility of CVs with job offers and highlights the most compatible ones.  
- **Source of input or destination of output**: Takes uploaded CVs and job specifications as input; generates a ranked list of CVs based on compatibility.  
- **Valid range, accuracy, and/or tolerance**: Evaluation is based on matching skills, experience, and key job requirements.  
- **Units of measure**: Percentage of compatibility.  
- **Timing**: Occurs when CVs are compared to job offers.  
- **Relationships to other inputs/outputs**: Related to the job offer posting interface and CV upload interface.  
- **Screen formats/organization**: List of CVs with a percentage of compatibility, ranked from highest to lowest.  
- **Window formats/organization**: Table or list in the employer dashboard for easy viewing.  
- **Data formats**: JSON for the evaluation result communication.  
- **Command formats**: N/A (runs in the background).  
- **End messages**: "Evaluation completed" or "No compatible CVs found."

---

Interface: CV Generation and Download Interface
- **Name of item**: CV Generation and Download Interface  
- **Description of purpose**: Allows users to generate a customized CV based on selected data and download it in an appropriate format.  
- **Source of input or destination of output**: Input from the user; output as a generated PDF or DOCX file.  
- **Valid range, accuracy, and/or tolerance**: The CV must contain relevant data based on the user's selection. Generated file size should be within acceptable limits (less than 2MB).  
- **Units of measure**: File size in MB.  
- **Timing**: Processed when the user generates the CV; download is immediate after generation.  
- **Relationships to other inputs/outputs**: Related to the CV upload interface and data customization.  
- **Screen formats/organization**: "Generate CV" button followed by a "Download" button.  
- **Window formats/organization**: Located in the user profile or CV creation section.  
- **Data formats**: PDF, DOCX for output; JSON for CV generation.  
- **Command formats**: HTTP POST request for generation, direct download for the file.  
- **End messages**: "CV generated successfully" or "Error generating CV."
---
### 3.2 Functions
GFR: General Functional Requirements  
JFR: Jobseeker Functional Requirements
CFR: Company Functional Requirements

####  Sprint 1

- **GFR2**: If a user wants to upload their current CV then the system MUST allow the user to upload their CV in a format that enables text extraction (PDF, txt, etc.)  if the system can extract the text correctly.	

- **JFR4**: If a user wants to input job-specific details then the system MUST allow the user to enter job specifications  they want to apply for  if the job specifications are saved correctly.	
	
- **JFR7**: If the user wants to download the generated CV then the system  COULD allow the user to download the CV in an appropriate format  if the user can successfully download the CV.	

- **JFR18**: If a user wants to download a CV  then the user SHOULD be able to choose the file type they want to download  if the type of the generated file matches the selected type.

- **CFR8**: If a user wants to post a job offer then the system MUST allow the user to input job specifications they want to offer  if the job offer is created successfully.


#### Sprint 2

- **JFR5**: If a user has entered a desired position then the system MUST identify useful data for the position and omit irrelevant information if the correct data is selected and irrelevant data is omitted.	
	
- **JFR6**: If the user has selected specific data then the system MUST generate a CV based on the selected data  if the generated CV reflects the selected data.

- **CFR9**: If a user wants to post a job offer then the system MUST generate  a job offer based on the given specifications  if the generated job offer reflects the specifications entered by the user.	

- **CFR11**: If the system evaluates CVs for a job position then the system MUST discard CVs that do not meet the fundamental requirements of the job  if the system discards incompatible CVs correctly.	

- **CFR12**: If CVs are being evaluated for compatibility then the system MUST highlight the CVs with the highest compatibility with the job position  if the system correctly highlights the most compatible CVs.

- **JR20**: If a user does not enter a job offer description the system MUST provide job recommendations that the user is qualified to apply for  if a list of suitable positions is generated.	

### Sprint 3

- **GFR1**: If a user wants to authenticate their account (sign up and log in) then the system SHOULD allow the user to sign up or log in using their credentials  if the user can successfully sign up or log in.		
	
- **JFR3**: If a user wants to upload an image for their CV then the system COULD allow the user to upload an image to be added to the CV  if the image is added to the CV correctly.	

- **CFR10**: If a user wants to upload multiple CVs then the system SHOULD allow the user to upload more than one CV   if the user can successfully upload multiple CVs.	

- **GFR14**: If an authenticated user generates a CV or job offer then the system SHOULD save the generated CVor job offer, if the CV or job offer is reflected in the user's history.

- **GFR15**: If a CV or job offer was previously generated then the authenticated user COULD have access to a history  where they can view that CV or job offer if the user can open the CV or job offer from the history.

### Undefined 

- **CFR13**: If multiple CVs are uploaded  then the system COULD display a hierarchical ranking of CVs ordered from highest to lowest compatibility with the job if the ranking reflects the correct order based on compatibility.

- **JFR16**: If a CV was previously generated then the authenticated user COULD be able to delete  that CV from the history  if the deleted CV is no longer reflected in the history.

- **JFR17**: If an authenticated user has previously generated CVs then the authenticated user SHOULD be able to select one of those CVs as the current/initial CV to generate a new one  if the user can select an old CV.

- **GFR19**: If a user wants to register on the platform then the user COULD be able to register using their LinkedIn account   if the system can access their information from their LinkedIn account.


---
### 3.3 Usability requirements

- The system SHOULD respond to user actions like uploading CVs, logging in, or generating job offers within 2-3 seconds. A fast and responsive interface is crucial for user satisfaction and preventing frustration.

- Design a clean, intuitive, and user-friendly interface that makes navigation easy. Clear labels, consistent layouts, and error feedback (like file format issues or invalid credentials) will improve the user experience significantly.

- The system SHOULD be able to scale to handle an increasing number of users and uploads without performance degradation. This is important to ensure the app can grow and support more employers, job seekers, and CV uploads as its user base expands.

- The system SHOULD support multiple CV formats for uploading (PDF, DOCX, TXT) and exporting (PDF, DOCX) while ensuring consistent text extraction and presentation.

- Developers MUST have clear and accessible documentation to guide software development.

---
### 3.4 Performance Requirements

- **PF-01** - The system must process and generate an optimized CV in less than **5 seconds** after the user selects the required data.
- **PF-02** - The platform must allow users to upload CVs in compatible formats (**PDF, DOCX, TXT**) and extract relevant information in less than **3 seconds**.
- **PF-03** - The system must support at least **100 simultaneous users** performing queries and generating CVs without performance degradation.
- **PF-04** - The compatibility evaluation between CVs and job offers must be completed in less than **2 seconds** for **90% of requests**.
- **PF-05** - The platform must handle the upload and analysis of up to **500 CVs per hour**, ensuring the database and processing system remain efficient under normal and high-demand conditions.

---

### 3.5 Logical Database Requirements

- **DB-01** - Each user must be associated with multiple CVs, allowing them to manage different customized versions for various job applications.
- **DB-02** - The relationship between CVs and job offers must be **many-to-many**, enabling a CV to match multiple job offers and a job offer to receive multiple applications.
- **DB-03** - The system must store the **CV generation history and user modifications**, keeping a maximum of the **last 10 versions per CV**.
- **DB-04** - CV compatibility data with job offers must be **updated in real-time** whenever a CV or job offer is modified.
- **DB-05** - **User and CV records must be retained for a minimum of 12 months**, ensuring data retention for analysis and CV optimization improvements.

---

### 3.6 Design Constraints

- **DC-01** - The system must be **web-responsive**, ensuring a smooth experience on both **mobile devices and desktops**.
- **DC-02** - **Django** must be used as the **backend framework**, with a **REST API architecture** to facilitate integration with external job platforms.
- **DC-03** - **Data processing must occur on a cloud-based infrastructure**, using secure storage to protect user privacy.
- **DC-04** - The system must **comply with GDPR** and other privacy regulations, ensuring encryption and secure handling of personal data.
- **DC-05** - The system design must be **modular and scalable**, allowing future expansions without compromising performance or stability.

## 4. Video
https://youtu.be/SEu0i01628M 

## 5. Project Managment
### Weekly Meetings and Retrospective
- [Weekly](https://github.com/fcastroj/AI-Need-Job/wiki/Reports)
- [Retrospectives](https://github.com/fcastroj/AI-Need-Job/wiki/Retrospective)