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
