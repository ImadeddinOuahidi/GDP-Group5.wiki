# SafeMed
## User Guide
### Adverse Drug Reaction Reporting System
*Clear, simple instructions for every user*

---

## Table of Contents

- [1. Overview](#1-overview)
- [2. Installation and Quick Start](#2-installation-and-quick-start)
- [3. Key Features](#3-key-features)
- [4. Sign In and Account Setup](#4-sign-in-and-account-setup)
- [5. Patient Tasks](#5-patient-tasks)
- [6. Doctor Tasks](#6-doctor-tasks)
- [7. Using the Mobile App](#7-using-the-mobile-app)
- [8. Troubleshooting](#8-troubleshooting)

---

## 1. Overview

SafeMed is a healthcare reporting system that helps patients report medicine side effects, and helps doctors review those reports quickly.

Think of SafeMed as a bridge between patients and healthcare professionals. Instead of filling out complicated medical forms, you just follow a simple step-by-step flow. You describe what happened, when it happened, and how serious it feels. That's it.

### What SafeMed Does

- Patients describe symptoms, choose the medicine, add photos or videos, and send the report in a few taps.
- Doctors can then review the report, check the AI guidance, and write advice back to the patient.
- The system keeps track of every report so nothing gets lost.

---

## 2. Installation and Quick Start

The easiest way to run SafeMed is with Docker. Docker starts the website, backend, database, file storage, and AI services all together — you don't need to set up anything separately.

### What You Need Before Starting

- Docker Desktop installed and running on your computer
- A terminal window (on Mac: search "Terminal"; on Windows: search "Command Prompt" or "PowerShell")
- The SafeMed project files downloaded to your computer

### Quick Start: Step by Step

1. Open Terminal.
2. Type the following to go to the demo folder (replace the path with where you saved the project):
```
   cd "/Users/YourName/Documents/GDP-Group5/final_submission/demo"
```
3. Copy the example settings file:
```
   cp .env.example .env
```
4. Start everything:
```
   docker-compose up -d
```
5. Wait 1–2 minutes for everything to load.
6. Open your browser and go to:
```
   http://localhost:3000
```

> 💡 **Already running?** If the system is already running, skip these steps. Just open http://localhost:3000 and sign in.

### Demo Login Accounts

SafeMed includes built-in demo accounts so you can test both sides of the system right away:

| Role    | Email              | Password  | Use For                       |
|---------|--------------------|-----------|-------------------------------|
| Patient | patient@demo.com   | Demo@123  | Testing the patient side      |
| Doctor  | doctor@demo.com    | Demo@123  | Testing the doctor review side|

*Figure 1. SafeMed login page — demo credentials are shown on screen.*

### Optional — Running the Mobile App

SafeMed also has a mobile app. For a class demo, the website is the easiest option. But if you want to try it on a phone, you can start the mobile app using Expo:
```
cd "/Users/YourName/GDP-Group5/final_submission/demo/mobile"
npm install
npx expo start
```

Scan the QR code shown in the terminal with the Expo Go app on your phone. The mobile app has the same key features: login, reporting, report history, notifications, and profile settings.

---

## 3. Key Features

Here is a quick look at everything SafeMed can do:

### For Patients

- Submit a side effect report using a simple 3-step form
- Search for a medicine by name, or add one if it is missing
- Attach photos and short videos to help explain the problem
- Use speech-to-text to describe symptoms by speaking (on supported devices)
- View all past reports in one place with status labels
- Request a doctor to personally review a report
- Read AI-generated urgency guidance and suggested next steps

### For Doctors

- View a dashboard showing all reports, high-priority cases, and pending reviews
- Read patient report details alongside AI analysis
- Write a medical review and recommendation back to the patient
- Add, edit, delete, and verify medicines in the medication list

---

## 4. Sign In and Account Setup

### How to Sign In

1. Open the SafeMed website at http://localhost:3000.
2. Type your email in the **Email or Username** box.
3. Type your password.
4. Click **Sign In**.

For a quick demo, the login page already shows the demo credentials — just click Sign In.

### How to Create a New Account

1. On the login page, click **Create Account**.
2. Fill in your personal details (name, email, password).
3. Choose whether you are a **Patient** or a **Doctor**.
4. Fill in the extra fields for your role.
5. Submit the form.

> 📋 **Role-specific fields:**
> - **Patients** will be asked for emergency contact details and blood group.
> - **Doctors** will be asked for license number and specialization.

---

## 5. Patient Tasks

### 5.1 Patient Home Page

After signing in, patients land on a simple dashboard. It has three main shortcuts: **Report Side Effect**, **View My Reports**, and **Settings**. It also shows recent activity and a profile completion bar.

*Figure 2. Patient home page with quick-action shortcuts.*

---

### 5.2 Submit a New Side Effect Report

Reporting is split into three steps so the form does not feel overwhelming.

#### Step 1 — Basic Information

1. Click **Report Side Effect**.
2. Search for the medicine name in the search box.
3. Select the correct medicine from the list.
4. Enter the dosage amount (for example, 500mg).
5. Enter how often you take it (for example, twice a day).
6. Choose how you take it, such as by mouth (oral).
7. Enter why you are taking the medicine.
8. Click **Next**.

*Figure 3. Step 1 of the side effect report form.*

#### Step 2 — Describe Symptoms

1. Describe the side effect in your own words.
2. Choose how serious it feels: mild, moderate, or severe.
3. Choose when it started: for example, within hours or within days.
4. If your device supports it, tap the microphone button to speak instead of type.
5. Click **Next**.

#### Step 3 — Additional Details

1. Choose the date when the problem started.
2. Add any extra notes that may help the doctor.
3. Upload photos or short videos if they help explain the issue.
4. Click **Submit**.

> 📎 **File Upload Rules (Web App)**
> - Maximum 5 files per report
> - Maximum 50 MB per file
> - Supported formats: JPEG, PNG, GIF, WebP, MP4, WebM, MOV

---

### 5.3 Adding a Medicine If It Is Missing

If you can't find the medicine you need in the search results, you can add it yourself:

1. Inside the report form, click **Can't find it?**
2. Type the medicine name.
3. Optionally add the generic name, category, and dosage form.
4. Save it and continue your report.

Doctors can later review and verify any medicine that patients add.

---

### 5.4 View Past Reports

The **My Reports** page shows all your past reports in one place.

1. Click **My Reports**.
2. Use the search bar to find a specific report.
3. Use the filter options to sort by status, severity, or date.
4. Click **View Details** on any report to read it in full.

*Figure 4. Patient report history with filters and status labels.*

---

### 5.5 Reading Report Details and AI Guidance

When you open a report, you can see everything you submitted. SafeMed may also show AI-based urgency guidance and suggested next steps based on your symptoms.

- **Print** — Save a paper copy of the report.
- **Export** — Download a digital copy of the report data.
- **Request Doctor Review** — Ask a doctor to personally look at your report.

*Figure 5. Report detail page showing urgency guidance and next steps.*

---

### 5.6 Requesting a Doctor Review

1. Open a report from **My Reports**.
2. Scroll down to the **Doctor Review** section.
3. Click **Request Doctor Review**.
4. Add any extra question or concern you want to include.
5. Submit the request.

After submitting, the system marks the report as waiting for doctor attention. You will be notified when a doctor responds.

---

### 5.7 Updating Your Profile and Settings

1. Click **Settings**.
2. Update personal details like your name or phone number.
3. Change your password if needed.
4. Adjust your notification preferences.
5. Save your changes.

---

## 6. Doctor Tasks

### 6.1 Doctor Dashboard

When a doctor signs in, they land on a dashboard that shows a summary of all reports. The top cards show total reports, severe cases, high-priority cases, and pending review requests — so it is easy to see what needs attention first.

1. Sign in with the doctor account.
2. Look at the top cards to see totals and urgent work.
3. Use the quick-action cards to open review requests, analytics, or medications.

*Figure 6. Doctor dashboard with report counts and review shortcuts.*

---

### 6.2 Reviewing Patient Requests

When a patient requests a review, doctors can read the full report and respond:

1. Open **Review Requests**.
2. Pick a patient report that needs attention.
3. Read the patient summary and AI analysis.
4. Click **Submit Review**.
5. Write your remarks in the text box.
6. Add a recommendation for the patient.
7. Choose an action: monitor, adjust medication, discontinue, or emergency care.
8. Submit the review.

The response goes straight back into the report record so the patient can read it.

---

### 6.3 Managing the Medicine List

1. Open **Medications**.
2. Use the search bar or filters to find a medicine.
3. Review the source and how many times the medicine has been reported.
4. Click the edit icon to update a medicine's details.
5. Click the delete icon only if a medicine needs to be removed entirely.

*Figure 7. Doctor medication management page.*

---

### 6.4 Adding a New Medicine

1. On the **Medications** page, click **Add Medication**.
2. Enter the medicine name.
3. Add the generic name if you know it.
4. Choose a category and dosage form.
5. Add common strengths — for example, 500mg.
6. Add an optional description and tags.
7. Check the preview area on the right to see how it will look.
8. Click **Create Medication**.

*Figure 8. Doctor form for adding a new medicine.*

---

### 6.5 Verifying Patient-Created Medicines

When a patient adds a medicine during a report, it is marked as unverified. Doctors keep the list clean by checking these:

1. Open **Medications**.
2. Switch to the **Pending Verification** tab.
3. Review the patient-created medicine entry.
4. Click **Verify** if the information looks correct.

---

## 7. Using the Mobile App

The mobile app works the same way as the website, but it is designed for phone screens. All the main features are available:

- Log in and sign out
- Submit a side effect report
- View report history
- Read notifications that link directly to report details
- Edit your profile
- Doctors can view the dashboard, open reviews, and manage medicines

> 📱 **Mobile notes:** The app supports photo and video attachments. Voice input is available on supported devices. Notifications take you directly to the relevant report.

---

## 8. Troubleshooting

Something not working? Here are the most common problems and their solutions.

---

**⚠ The website does not open**
- Make sure Docker Desktop is running on your computer.
- Open a terminal, go to the demo folder, and run: `docker-compose up -d`
- Then open http://localhost:3000 in your browser.

---

**⚠ Login says the email or password is wrong**
- Use the demo credentials shown on the login page.
- If it still fails, reseed the demo accounts by running: `docker-compose exec backend npm run seed:demo-users`

---

**⚠ The page loads but data is missing**
- Refresh the page once.
- Wait a few seconds — the system needs a moment after starting.
- If the problem continues, restart the backend: `docker-compose restart backend`

---

**⚠ I cannot find the medicine I need**
- Try searching with a brand name or a generic name.
- Click **Can't find it?** in the form and add it manually.

---

**⚠ I want to stop everything**
- Open a terminal in the demo folder and run: `docker-compose down`

---