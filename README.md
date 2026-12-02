# Human-LLM Collaborative Domain Modeling 

In this session we will use the BESSER Web Modeling Editor (WME) and an AI assistant that helps you create UML class diagrams through a conversational interface. [Click on this link to access the tool](https://streamlit-rule-agent.azurewebsites.net/).

---

## Tool Overview

The application has **two main components**:


![Chatbot modeling assistant](resources/domain_modeling_assistant.png "BESSER WME")

### 1. **BESSER Web Modeling Editor**
- Displays the UML class diagram being edited with the chatbot assistant.
- The UML class diagrams include classes, attributes, enumerations, and relationships.
- Updates automatically after each answer.

### 2. **Chat assistant (Bottom Left)**
- Click the chat icon to expand/collapse.
- Select the profile and case for the session.
- Answer questions about the domain model.

### 3. **Domain description (Top Right)**
- Click the Domain Description panel to view the selected case.
- Your answers should be based on the information provided in the domain description.

---

## Phases in the Modeling Assistant

### **Phase 1: Initial modeling phase**
- Select the 'Medium - I understand UML concepts' profile. 
- Select one of the five cases to model.
- Please work on each exercise in a new browser window.

The chatbot will propose an initial model for the domain in the text description. 

### **Phase 2: Refinement modeling phase**
The assistant will raise questions to refine the model presenting two alternatives.

**Example Question:**
```
Should the relationship between Requisition and Appointment be modeled as a composition or as an association?

For example:
1. Use composition, Appointment would depend on Requisition for its existence.
2. Use association, Appointment could exist independently of Requisition, and can also be linked to multiple requisitions.

Which option is better for you?

Option 1: Composition is needed because class Appointment depends on Requisition.
Option 2: Association is sufficient because class Appointment exists independently of Requisition.
```

**For your answer:**
- Select Option 1 or Option 2 based on the understanding of the domain.
- If you have doubts, select "I am not sure and need help to decide" to ask for a recommendation from the LLM and then select your preferred option.

**Assistant actions:**
- After each answer, the diagram is updated if needed.
- When all the questions are answered, the chatbot shows the Final proposed model. 

### **Phase 3: Review the Final Model**
After all questions are answered:
- You can select to view the Initial Model or Final Model in the editor.
- Files are provided with the differences highlighted between Initial Model and Final Model.
- The bot will provide a session id to complete the [survey](https://forms.cloud.microsoft/e/GnWQVdNHSD).
---

## Research information

For more information about the tool you can check the [blog post](https://modeling-languages.com/human-llm-modeling-collaboration/), and [Human-LLM collaborative domain modeling paper](https://link.springer.com/article/10.1007/s10270-026-01414-5).

The following forms are part of the study: 
1. [Participant Information](resources/participant-consent-form.pdf)
2. [Informed Consent](resources/participant-information-sheet.pdf)

---

## Survey of the tool

We kindly ask you to complete a short survey about your experience using the tool: [Click on this link to access the survey](https://forms.cloud.microsoft/e/GnWQVdNHSD).

## QR code

| | |
|---|---|
| ![QR code](resources/qrcode.png) | &nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|