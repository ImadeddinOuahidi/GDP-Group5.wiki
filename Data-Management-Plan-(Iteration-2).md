## 1. Summary of Data to Store

Our system uses **MongoDB** to manage data in flexible JSON-style documents. The main entities are:

### Users Collection (`users`)

Stores patients and doctors.

- `_id`
- `firstName`, `lastName`, `email`, `phone`, `dateOfBirth`, `gender`, `address`
- `role` (patient, doctor, admin)
- `password` (hashed, never plain text)
- `doctorInfo` (license, specialization, consultation fee, etc.)
- `patientInfo` (blood group, allergies, chronic conditions, emergency contact, insurance info)
- `isActive`, `isEmailVerified`, `timestamps`

---

### Medicines Collection (`medicines`)

Stores detailed medicine information.

- `_id`
- `name`, `genericName`, `brandName`
- `manufacturer` (name, country, licenseNumber)
- `category`, `therapeuticClass`, `drugClass`
- `dosageForm`, `strength`, `route`
- `prescriptionRequired`, `controlledSubstance`
- `knownSideEffects` (effect, severity, frequency)
- `interactions` (drug-drug, food, disease)
- `dosing` (adult, pediatric, elderly)
- `storage`, `shelfLife`, `approvalInfo`
- `pricing`, `availability`
- `warnings`, `precautions`
- `audit fields` (createdBy, updatedBy, timestamps)

---

### Report Side Effects Collection (`reportSideEffects`)

Stores adverse drug reaction (ADR) reports.

- `_id`
- `reportedBy` (User ID), `reporterRole`
- `medicine` (Medicine ID) + medicineDetails
- `patient` (User ID) + patientInfo
- `sideEffects` (effect, severity, onset, duration, treatment)
- `medicationUsage` (indication, dosage, start/end dates, adherence)
- `reportDetails` (incidentDate, seriousness, outcome, reportDate)
- `causalityAssessment` (algorithm, score, assessedBy)
- `followUp` (corrections, updates, notes)
- `status` (Draft, Submitted, Under Review, Reviewed, Closed)
- `priority` (Low, Medium, High, Critical)
- `regulatoryInfo` (authority reports, expedited deadlines)
- `dataQuality` (completeness, qualityScore)
- `audit trail` (lastModifiedBy, version, timestamps)

---

### Symptom Progression Collection (`symptomProgressions`)

Tracks long-term symptom data for patients.

- `_id`
- `originalReport` (ReportSideEffect ID)
- `patient` (User ID), `medicine` (Medicine ID)
- `symptom` (name, bodySystem, description)
- `timeline` (startDate, endDate, totalDuration, ongoing)
- `progressionEntries` (entryDate, severity, frequency, pattern, impact, interventions, notes)
- `analytics` (trendDirection, averageSeverity, improvementRate)
- `alerts` (critical warnings for worsening symptoms)
- `status` (Active, Resolved, Chronic, Closed)
- `timestamps`

---

## 2. Sample Documents

Since MongoDB is non-relational, here are example **JSON documents** from each collection:
```json
User (Patient)

{
  "_id": "ObjectId('652dbe1234ab56cdef901234')",
  "firstName": "Sarah",
  "lastName": "Williams",
  "email": "sarah.williams@example.com",
  "role": "patient",
  "patientInfo": {
    "bloodGroup": "O+",
    "allergies": ["Penicillin"],
    "chronicConditions": ["Asthma"]
  },
  "isActive": true,
  "createdAt": "2025-10-09T12:00:00Z"
}


User (Doctor)

{
  "_id": "ObjectId('652dbe1234ab56cdef901235')",
  "firstName": "Dr. John",
  "lastName": "Smith",
  "email": "john.smith@hospital.org",
  "role": "doctor",
  "doctorInfo": {
    "licenseNumber": "MD123456",
    "specialization": "Cardiology",
    "yearsOfExperience": 15,
    "consultationFee": 200
  },
  "isActive": true,
  "createdAt": "2025-10-09T12:00:00Z"
}

Medicine

{
  "_id": "ObjectId('652dbe1234ab56cdef901235')",
  "firstName": "Dr. John",
  "lastName": "Smith",
  "email": "john.smith@hospital.org",
  "role": "doctor",
  "doctorInfo": {
    "licenseNumber": "MD123456",
    "specialization": "Cardiology",
    "yearsOfExperience": 15,
    "consultationFee": 200
  },
  "isActive": true,
  "createdAt": "2025-10-09T12:00:00Z"
}

Report Side Effect

{
  "_id": "ObjectId('652dbe1234ab56cdef901237')",
  "reportedBy": "ObjectId('652dbe1234ab56cdef901234')",
  "reporterRole": "patient",
  "medicine": "ObjectId('652dbe1234ab56cdef901236')",
  "patient": "ObjectId('652dbe1234ab56cdef901234')",
  "sideEffects": [
    {
      "effect": "Severe stomach pain",
      "severity": "Severe",
      "onset": "Within hours",
      "duration": { "value": 2, "unit": "days" }
    }
  ],
  "reportDetails": {
    "incidentDate": "2025-10-07",
    "reportDate": "2025-10-09",
    "seriousness": "Serious",
    "outcome": "Hospitalization"
  },
  "status": "Submitted",
  "priority": "High",
  "createdAt": "2025-10-09T12:00:00Z"
}

Symptom Progression

{
  "_id": "ObjectId('652dbe1234ab56cdef901238')",
  "originalReport": "ObjectId('652dbe1234ab56cdef901237')",
  "patient": "ObjectId('652dbe1234ab56cdef901234')",
  "medicine": "ObjectId('652dbe1234ab56cdef901236')",
  "symptom": {
    "name": "Stomach Pain",
    "bodySystem": "Gastrointestinal"
  },
  "timeline": { "startDate": "2025-10-07", "isOngoing": true },
  "progressionEntries": [
    {
      "entryDate": "2025-10-08",
      "daysSinceOnset": 1,
      "severity": { "level": "Severe", "numericScore": 8 },
      "frequency": "Constant",
      "pattern": "Worsening"
    }
  ],
  "analytics": { "trendDirection": "Worsening", "averageSeverity": 8 },
  "status": "Active",
  "createdAt": "2025-10-09T12:00:00Z"
}
```

## 3. Initial Security Plan

### Authentication & Authorization
- Passwords stored with **bcrypt hashing** (never plain text).
- **Role-based access control** (patient, doctor).

### Access Restriction
- Patients can only view their own reports.
- Doctors can view reports.

### Encryption
- **HTTPS/TLS** for all communication.
- **MongoDB encryption at rest** for sensitive collections.


---

## 4. Mapping Functional Requirements to Data Storage

| Functional Requirement        | Relevant Model(s)         | Fields / Mechanism |
|-------------------------------|---------------------------|---------------------|
| Submit ADR report             | `reportSideEffects`       | reportedBy, medicine, sideEffects, reportDetails |
| Validate reports              | `reportSideEffects` schema | Required fields: reportedBy, medicine, sideEffects.effect |
| Securely store reports        | `reportSideEffects`, `symptomProgressions` | Encrypted collections |
| Staff secure login            | `users`                  | Role-based (doctor) |
| Identify duplicates           | `reportSideEffects`       | Combination of patient + medicine + effect |
| Mark severity                 | `reportSideEffects.sideEffects.severity` | Auto-priority assignment |
| Secure uploads                | `reportSideEffects`       | File upload fields for text report or voice audio file or an image |
| Restrict unauthorized access  | `users.role`             | Access middleware |
| Track submission time         | `reportSideEffects.reportDetails.reportDate` | Auto timestamps |
| No plain text passwords       | `users.password`         | bcrypt hashing |
| Role-based access             | `users.role`             | Patient/Doctor/Administrator separation |
| Validation errors             | API + schema validation  | Custom error messages |

