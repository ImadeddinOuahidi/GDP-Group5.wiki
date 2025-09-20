## Use Case 1: Submit an ADR Report
**Goal:** Patient submits a side effect report.  
**Actor:** Patient  
 
**Inputs:**  
- Text description of side effect.  
 
**System Actions:**  
- Validate the input.  
- Store the report securely in the database. 
- Run severity analysis on the report.   
 
**Outputs:**  
- Confirmation message to the patient.  
![uc1](https://github.com/ImadeddinOuahidi/GDP-Group5/blob/main/docs/images/useCase1.png)

## Use Case 2: Submit a Side Effect Report via Voice
**Goal:** Patient submits a side effect report using voice.  
**Actor:** Patient  

**Inputs:**  
- Voice recording of the side effect.  

**System Actions:**  
- Transcribe audio to text.  
- Save the transcription securely in the database.  
- Run severity analysis on the transcription.  

**Outputs:**  
- Confirmation message to the patient. And if the audio is unclear, the system prompts the patient to re-record. 
![uc1](https://github.com/ImadeddinOuahidi/GDP-Group5/blob/main/docs/images/usecase2.png)

## Use Case 3: Submit a Side Effect Report with Photo
**Goal**: Patient submits a side effect report using a photo.
**Actor**: Patient

**Inputs**:

* Photo or image showing the side effect (e.g., rash, swelling).

**System Actions**:

* Validate and securely upload the image.
* Store the image in the database linked to the report.
* Run AI analysis on the image and attach findings to the report.

**Outputs**:

* Confirmation message to the patient.
* If the image format/quality is invalid, the system prompts the patient to re-upload.
![uc1](https://github.com/ImadeddinOuahidi/GDP-Group5/blob/main/docs/images/usecase3.png)

## Use Case 4: Review ADR Reports
**Goal**: Healthcare staff reviews submitted ADR reports.
**Actor**: Healthcare Staff

**Inputs**:

* Search or filter request (e.g., by severity, date, or drug name).

**System Actions**:

* Authenticate staff login.
* Retrieve and display relevant ADR reports.
* Highlight any reports flagged as urgent or duplicates.

**Outputs**:

* Reports displayed to staff for review.
* Staff can take further action (confirm duplicates, prioritize urgent cases).
![uc1](https://github.com/ImadeddinOuahidi/GDP-Group5/blob/main/docs/images/usecase4.png)
