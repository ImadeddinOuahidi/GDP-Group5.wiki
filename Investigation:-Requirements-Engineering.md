## What is requirements engineering?
Requirement engineering is an approach that defines, creates, and verifies the requirements of a software product to guarantee its effectiveness by specifying, validating, and managing the needs of stakeholders. (GeeksforGeeks, 2025)

---

## In an agile/iterative software development setting, will you undergo this process once or multiple times?
In an agile/iterative software development setting, the requirements engineering process will be undergone multiple times because it is iterative. Requirements are progressively refined and validated in each sprint or iteration due to new requirements being added or existing ones refined to satisfy stakeholder needs. (GeeksforGeeks, 2025)

---

## Requirements Engineering Activities and Participants

1. **Feasibility Study**  
   Mainly concentrates on technical feasibility, operational feasibility, economic feasibility (most important), legal feasibility (less considered), and schedule feasibility. (GeeksforGeeks, 2025)  
   **Participants:** Project managers, business analysts, stakeholders.

2. **Requirements Elicitation**  
   Gathers information about the needs and expectations of stakeholders. Techniques include interviews, surveys, focus groups, observation, and prototyping. (GeeksforGeeks, 2025)  
   **Participants:** Software engineers, business analysts, stakeholders.

3. **Requirements Specification**  
   Creates a clear and comprehensive document describing system requirements. (GeeksforGeeks, 2025)  
   **Participants:** System engineers, business analysts, stakeholders.

4. **Requirements Verification and Validation**  
   Ensures requirements are complete, consistent, and accurate based on stakeholder needs. (GeeksforGeeks, 2025)  
   **Participants:** Test engineers, business analysts, stakeholders.

5. **Requirements Management**  
   Involves analyzing, documenting, tracking, prioritizing, and controlling communication with stakeholders. (GeeksforGeeks, 2025)  
   **Participants:** Developers, testers, project managers, business analysts, stakeholders.

---

## Participant Role Definitions

- **Project Manager:** Plans, executes, and monitors the project; ensures requirements align with scope, budget, and schedule.  
- **Data Scientist / AI Engineer:** Gathers, analyzes, and documents requirements.  
- **Stakeholder:** End-users, clients, management, or sponsors.  
- **System Engineers:** Focus on non-functional requirements.  
- **Test Engineers:** Conduct testing during implementation and create test scenarios.  
- **Software Engineers:** Focus on functional requirements and system building.

---

## Role Assignments (Group 5)

- **Project Manager:** Imadeddin Ouahidi  
- **Business Analysts:** Imadeddin Ouahidi, Anji Reddy, Lohitha Vodnala  
- **Stakeholder:** Mark Chai  
- **Test Engineers:** Anji Reddy, Lohitha Vodnala  
- **Developers:** Imadeddin Ouahidi, Anji Reddy, Lohitha Vodnala  
- **System Engineer:** Lohitha Vodnala  

---

## Functional Requirements

- The system shall allow patients to upload side-effect reports in text, voice, or photo format.  
- The system shall identify and deduplicate reports within a configurable time period.  
- The system shall generate a severity triage label (Critical, High, Medium, Low, Unknown).  
- The system shall send notifications when a unique case is created or updated based on settings.  

---

## Non-Functional Requirements

- **Performance:** The system shall process and display results within 5–10 seconds.  
- **Reliability:** The system shall achieve 99.9% uptime for the processing queue.  
- **Scalability:** The system shall support 10,000 concurrent patient reports without performance issues.  
- **Security:** All patient data shall be encrypted during transmission.  

---

## Project Artifacts from Requirements Engineering

- **Requirements Specification Document (SRS):** Detailed description of functional and non-functional requirements.  
- **Use Case Diagrams / User Stories:** Representations of user interactions with the system.  
- **Prototypes / Mockups:** Wireframes, UI mockups, or interactive prototypes to help stakeholders visualize functionality.  

---

## Requirements Elicitation

Requirements elicitation is the process of gathering, discovering, and clarifying stakeholder needs for a software system. It involves direct interaction with clients, end-users, and other stakeholders to collect both **functional** and **non-functional requirements**. The goal is to bridge the gap between what stakeholders want and what developers can build.

---

## Steps in Requirements Elicitation

1. **Preparation:** Learn the domain and identify stakeholders.  
2. **Stakeholder Engagement:** Decide who provides input.  
3. **Information Gathering:** Use interviews, surveys, observations, etc.  
4. **Analysis and Clarification:** Refine and resolve conflicts.  
5. **Documentation:** Write requirements clearly.  
6. **Validation:** Confirm with stakeholders.  

**Hardest Step:** Information gathering — because clients may be unsure of needs, or stakeholders may have conflicting expectations.

---

## Key Things to Identify with Clients

- **Business goals:** What problem are they trying to solve?  
- **User needs:** Who will use the system and how will it help them?  
- **Functional scope:** What features must be included?  
- **Constraints:** Budget, timeline, technology, or regulations.  
- **Success criteria:** How the client will measure success.  

**Sample Questions:**  
- What problem should this system solve?  
- Who are the main users and what do they need? Are there existing tools to improve?  
- What is your timeline and budget?  
- What would “success” look like after launch?  

---

## References

- GeeksforGeeks. (2025, July 11). *Requirements Engineering Process in Software Engineering*. https://www.geeksforgeeks.org/software-engineering/software-engineering-requirements-engineering-process/  
- Sommerville, I. (2015). *Software Engineering (10th Edition)*. Pearson. https://www.pearson.com/store/p/software-engineering/P100000203031/  
- MedWatch: https://www.fda.gov/safety/medwatch-fda-safety-information-and-adverse-event-reporting-program  
