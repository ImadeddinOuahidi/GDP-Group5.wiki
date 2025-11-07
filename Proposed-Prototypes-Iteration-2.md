## Prototype 1: Text-Based ADR Report Submission
**Goal:** Allow patients to submit detailed adverse drug reaction (ADR) reports securely.  

**Features:**
- Validates required fields before submission.  
- Stores reports in an encrypted database.  
- Runs automated severity analysis on the submitted text.  
- Displays confirmation or error messages.  
- Integrated with duplicate detection and role-based access modules.  

---

## Prototype 2: Voice-Based ADR Report Submission
**Goal:** Enable patients to submit reports using voice input for improved accessibility.  

**Features:**
- Voice recording feature for patients.  
- Automatic speech-to-text transcription using AI.   
- Severity analysis based on transcription results.  
- Secure audio upload and confirmation feedback.  

---

## Prototype 3: Photo-Based ADR Report Submission
**Goal:** Allow patients to attach images of physical side effects.  

**Features:**
- Secure image upload (JPG/PNG).  
- Format and size validation.  
- AI-powered image analysis to detect visual severity indicators.  
- Linking images to corresponding patient reports.  

---

## Prototype 4: Duplicate Report Detection
**Goal:** Identify and flag potential duplicate ADR submissions.  

**Features:**
- Compare new submissions (text, photo, or voice) against existing reports.  
- Automatically flag duplicates for doctor/staff review.

---

## Prototype 5: Doctor Review Dashboard
**Goal:** Provide healthcare staff with a secure dashboard for reviewing ADR reports.  

**Features:**
- Role-based access control for staff users.  
- Login and authentication system for authorized access.  
- Filter/search reports by severity, date, or drug name.  
- Highlight urgent or duplicate cases.  
- Ability to mark reports as “Reviewed” or “Requires Follow-up.”  
- Clean, responsive interface for usability.  

---

## Prototype 6: Secure Data Management System
**Goal:** Ensure all ADR submissions are securely stored and backed up.  

**Features:**
- Encrypted database storage for text, audio, and images.  
- Automatic backups and recovery system.  
- Data access rules based on user roles (Patient/Doctor).  

---

## Prototype 7: Error Handling and Validation
**Goal:** Provide meaningful feedback when validation fails.  

**Features:**
- Display clear error messages for missing or invalid inputs.  
- Different messages for text, voice, and image reports.  
- Guide users to correct and resubmit.  

---

## Prototype 8: Role-Based Access and Authentication
**Goal:** Differentiate access and permissions between Patients and Healthcare Staff.  

**Features:**
- Secure login for both user types.  
- Patients: submit and view personal reports only.  
- Doctors: view, filter, and manage multiple reports.  
- Restrict unauthorized access.  
