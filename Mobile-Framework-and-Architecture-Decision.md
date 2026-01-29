**Student:** Imadeddin Ouahidi  
**Iteration:** Week 3  

## Task Description
Decide on the mobile framework and architecture for the SafeMed application to ensure scalability, maintainability, and efficient development.

## Chosen Framework
**React Native**

### Reasoning for Choosing React Native
- **Cross-platform development:** Write one codebase for both iOS and Android, reducing development time and effort.  
- **Rich ecosystem:** Wide range of libraries and community support for rapid feature implementation.  
- **Hot Reloading:** Speeds up development by allowing live updates without rebuilding the app.  
- **Integration with AI Services:** Easier integration with backend APIs and AI services for features like duplicate detection and severity analysis.  
- **Maintainability:** Shared codebase allows consistent updates and bug fixes across platforms.

## Mobile App Architecture
The application will follow a **modular, component-based architecture**:  

1. **Presentation Layer**  
   - React Native components for UI  
   - Screens organized by feature modules (e.g., Medication Reports, Severity Analysis)  

2. **State Management**  
   - **Redux** or **Context API** for managing global app state  
   - Ensures predictable state flow for duplicate detection and severity results  

3. **Service Layer / API Integration**  
   - Handles communication with backend services  
   - Responsible for:  
     - Sending new medication reports  
     - Receiving duplicate detection results  
     - Receiving severity analysis results  

6. **Navigation**  
   - **React Navigation** for stack and tab navigation  

### Proposed Directory Structure
```
/SafeMedApp
│
├── /assets # Images, fonts, icons
├── /components # Reusable UI components
├── /screens # Feature screens
├── /services # API calls and AI service integration
├── /redux # State management (actions, reducers)
├── /utils # Helper functions
├── App.js # Entry point
└── package.json

```
## Next Steps
- Set up the React Native project  
- Implement basic navigation
- Integrate with backend APIs for duplicate detection and severity analysis  

## Verification Method
- Documentation of the decision on the Wiki  
- Project repository initialized with React Native and basic project structure
