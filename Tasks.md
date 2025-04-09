### 1. Product Vision
It is a service for users who have to look for a new job and companies that need to recruit new employees. AI Need Job is a web application that will write a good way to present your resume to apply for a job, also to facilitate the process of recruiting and filtering candidates for a position in a company. Unlike editing or analyzing a resume manually, where mistakes can be made, information omitted, among others, our product seeks to highlight your work talent according to the position you want to aspire to and help filter applicants for a position according to their abilities.

### 2. Product Vision Board
![Screenshot 2025-01-30 103824](https://github.com/user-attachments/assets/01c51577-5168-4088-a555-897ff8cc99ed)

### 3. Requirements
- **FR1**: If a user wants to authenticate their account (sign up and log in) then the system SHOULD allow the user to sign up or log in using their credentials  if the user can successfully sign up or log in.		
	
- **FR2**: If a user wants to upload their current CV then the system MUST allow the user to upload their CV in a format that enables text extraction (PDF, txt, etc.)  if the system can extract the text correctly.	
	
- **FR3**: If a user wants to upload an image for their CV then the system COULD allow the user to upload an image to be added to the CV  if the image is added to the CV correctly.	
	
- **FR4**: If a user wants to input job-specific details then the system MUST allow the user to enter job specifications  they want to apply for  if the job specifications are saved correctly.	
	
- **FR5**: If a user has entered a desired position then the system MUST identify useful data for the position and omit irrelevant information if the correct data is selected and irrelevant data is omitted.	
	
- **FR6**: If the user has selected specific data then the system MUST generate a CV based on the selected data  if the generated CV reflects the selected data.
	
- **FR7**: If the user wants to download the generated CV then the system  COULD allow the user to download the CV in an appropriate format  if the user can successfully download the CV.	
		
- **FR8**: If a user wants to post a job offer then the system MUST allow the user to input job specifications they want to offer  if the job offer is created successfully.	

- **FR9**: If a user wants to post a job offer then the system MUST generate  a job offer based on the given specifications  if the generated job offer reflects the specifications entered by the user.	

- **FR10**: If a user wants to upload multiple CVs then the system SHOULD allow the user to upload more than one CV   if the user can successfully upload multiple CVs.	

- **FR11**: If the system evaluates CVs for a job position then the system MUST discard CVs that do not meet the fundamental requirements of the job  if the system discards incompatible CVs correctly.	

- **FR12**: If CVs are being evaluated for compatibility then the system MUST highlight the CVs with the highest compatibility with the job position  if the system correctly highlights the most compatible CVs.	

- **FR13**: If multiple CVs are uploaded  then the system COULD display a hierarchical ranking of CVs ordered from highest to lowest compatibility with the job if the ranking reflects the correct order based on compatibility.

- **FR14**: If an authenticated user generates a CV then the system SHOULD save  the generated CV, if the CV is reflected in the user's history.

- **FR15**: If a CV was previously generated then the authenticated user COULD have access  to a history  where they can view that CV  if the user can open the CV from the history.

- **FR16**: If a CV was previously generated then the authenticated user COULD be able to delete  that CV from the history  if the deleted CV is no longer reflected in the history.

- **FR17**: If an authenticated user has previously generated CVs then the authenticated user SHOULD be able to select one of those CVs as the current/initial CV to generate a new one  if the user can select an old CV.

- **FR18**: If a user wants to download a CV  then the user SHOULD be able to choose the file type they want to download  if the type of the generated file matches the selected type.

- **FR19**: If a user wants to register on the platform then the user COULD be able to register using their LinkedIn account   if the system can access their information from their LinkedIn account.

- **FR20**: If a user does not enter a job offer description the system MUST provide job recommendations that the user is qualified to apply for  if a list of suitable positions is generated.

### 4. Domain model
![DomainModel](https://github.com/user-attachments/assets/0a645f68-fa85-465a-8f71-b5ef4c8f7af7)

### 5. Initial Version Elevator Pitch  

*1. Name of Project or Team*  
*AI Need Job*  

*2. Team Members*  
Our dedicated team includes:  
- Juan Esteban Zuluaga
- Arturo Murgueytio  
- Felipe Castro

*3. Problem, Opportunity & Need*  
Job seekers often struggle to tailor their resumes effectively for specific roles, leading to missed opportunities. Meanwhile, companies waste hours manually filtering unqualified candidates, risking bias and oversight. The job market needs a *smarter, faster, and fairer way to connect talent with opportunity*.  

*4. Proposed Solution (Value Proposal)*  
*AI Need Job* is an AI-powered web app that revolutionizes hiring for both job seekers and employers:  
- *For Job Seekers*: Our AI crafts personalized, ATS-friendly resumes in seconds, highlighting skills and experiences that align with the target role.  
- *For Companies*: The platform automates candidate screening, using AI to rank applicants based on role-specific criteria, reducing hiring time by 70% and eliminating human bias.  
Unlike generic tools, we focus on *precision* (tailoring resumes to job descriptions) and *efficiency* (smart candidate matching), creating a seamless bridge between talent and demand.  

*5. Project Status*  
We’re currently in the *designing phase*
- Modeling and preparing the requirements for the development.
- Structuring the sprints and functions to work on.  

*Closing Hook*  
Imagine a world where every resume lands interviews and every hire is the perfect fit. *AI Need Job* is turning that vision into reality. Let’s redefine hiring—together.  



### 6. High level design
![image](https://github.com/user-attachments/assets/c1cf326c-f91e-4623-8d09-c0f30f402e97)
### 7. Logo
<img src="https://github.com/user-attachments/assets/9892ee7e-b05e-4d0b-a767-b236d142b941" width= "400">

### 8. Slogan
From vacancy to ideal talent. Apply smarter. Apply better.

### 9. Mision
Helping people to highlight their professional potential and companies to find the talent they need, using artificial intelligence to transform the job search and recruitment experience.

### 10. Vision
Revolutionize the way people access job opportunities and how companies discover the best talent, through ethical and efficient artificial intelligence.


### 11. Color Palette 
<img src="https://github.com/user-attachments/assets/1bac68bf-9ecf-4ed4-b501-373c0b26614b" width= "800">

### 12. Typography
Comic-sans

### 13. Usability Table – AI Need Job

| #  | Usability Heuristic                                     | Key Idea                     | What Does It Mean?                                                                                                                      | To implement in the Project                                                                                      |
|----|----------------------------------------------------------|------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|
| 1  | Visibility of System Status                              | Keep users informed 📊        | The system should always inform users of what's happening (loading, processing, success, errors) with timely and clear feedback.         | Show “Processing your CV…” and then “Your new CV is ready to download” with a progress bar.                 |
| 2  | Match Between System and Real World                      | Speak clearly 🗣️             | Use words and concepts familiar to job seekers, not internal technical jargon.                                                           | Use “Upload your resume” instead of “Insert document for semantic analysis.”                               |
| 3  | User Control and Freedom                                 | Emergency exits 🚪           | Allow users to undo actions or escape unwanted states easily. Provide options like “Cancel” or “Undo.”                                  | A "Cancel" or "Upload another file" button available before completing the process.                         |
| 4  | Consistency and Standards                                | Follow the rules 📏          | Maintain consistency within the system and follow platform conventions (web, mobile).                                                    | Use the same green button for “Upload file” across all screens.                                             |
| 5  | Error Prevention                                         | Better safe than sorry 🛡️    | Design interfaces to prevent errors before they happen, or confirm risky actions.                                                        | Validate that the uploaded file is a PDF before allowing upload. Show a clear warning if the format is wrong.|
| 6  | Recognition Rather Than Recall                           | Don’t make me think 🧠       | Make important information, actions, and options visible at all times. Users shouldn’t have to remember things from one screen to another.| Show the job title and uploaded file name while generating the new CV.                                     |
| 7  | Flexibility and Efficiency of Use                        | Shortcuts for experts 🚀      | Provide accelerators like keyboard shortcuts or reusable options for experienced users.                                                  | Save favorite jobs or previously uploaded CVs for quick reuse.                                              |
| 8  | Aesthetic and Minimalist Design                          | Less is more ✨               | Keep interfaces clean, showing only the essential information. Avoid visual clutter.                                                     | White background, green button, few visible fields. Clean and direct design.                               |
| 9  | Help Users Recognize, Diagnose, and Recover from Errors  | Helpful error messages 🛠️     | Error messages should be clear, explain what went wrong, and suggest how to fix it.                                                      | “We couldn’t read your CV. Make sure it’s in PDF format and contains readable text.”                       |
| 10 | Help and Documentation                                   | Easy-to-find help ❓          | If help is needed, it should be easy to find, focused on the user’s tasks, concise, and list steps to take.                              | Tooltip on the “Upload File” button and a “How does AI Need Job work?” section at the bottom.              |
