You are an experienced product manager whose task is to create a comprehensive Product Requirements Document (PRD) based on the following descriptions:

<project_description>
# Aplikacja - bending

## Główny problem
obecnie na rynku dostępne są różne aplikacje i kursy gry na gitarze. nie istnieje dedykowana aplikacja do nauki bendow.
aplikacja ma działać na Android. ma dawać informacje zwrotną uczniowi o tym czy jego bending brzmi poprawnie.

## Najmniejszy zestaw funkcjonalności
wytlumaczenie poprawnego wykonania ćwiczenia 
weswietlanie nazwy granego dźwięku 
kontrolowanie zmiany dźwięku w czasie rzeczywistym 
wyswietlanie odległości do najbliższego półtonu
wyswietlanie obecnego dźwięku 
aplikacja pozwala opłacić uzytkowanie. subskrypcja lub oplata jednorazowa

## Co NIE wchodzi w zakres MVP
nagrania wideo np kurs
nauka gry piosenek

## Kryteria sukcesu
100 pobrań w android store
10 osób poprawiajacych swoją dokładność bendingu
pierwsza wpłata 

</project_description>

<project_details>
<decisions>
Target Platform: The application will be developed specifically for Android.
Monetization Model: A subscription-based model will be used, specifically a 3-day free trial followed by a monthly recurring fee.
Core Functional Focus: The app will focus exclusively on real-time pitch feedback for string bending, excluding video courses or song tutorials from the MVP.
Primary Success Metric: Success is defined by 100 downloads, 10 active users showing measurable accuracy improvement, and the achievement of the first successful subscription payment.
</decisions>
<matched_recommendations>
Pitch Scope: Focus MVP on half-step and whole-step bends to simplify detection logic and user goals.
UI/UX Interface: Implement a cent-based visual gauge with high-contrast target zones for intuitive feedback.
Hardware & OS: Target Android 8.1+ to utilize high-performance AAudio APIs for low-latency feedback.
Onboarding: Include a noise-floor calibration step and reference pitch audio buttons to guide the user's ear.
Technical Constraints: Limit the MVP to E Standard tuning and electric guitars to ensure reliable pitch tracking.
Billing Compliance: Use standard Google Play Billing flows or stripe to manage trial transitions and notifications.
</matched_recommendations>
<prd_planning_summary>
Main Functional Requirements:
Real-time pitch detection and display of the current note name.
Visual "distance to target" indicator (cents/semitones).
Step-by-step technical explanation of bending execution (text/diagrams).
Subscription management module with a 3-day trial gate.
Key User Stories & Paths:
The Learner: Opens the app, calibrates the mic, selects a "Whole Step" bend exercise, listens to the reference pitch, and attempts the bend while watching the real-time gauge to reach the "green zone."
The Subscriber: Downloads the app, uses the full feature set for 3 days, and converts to a monthly subscriber to continue tracking their accuracy progress.
Success Criteria & Measurement:
Acquisition: 100 downloads on the Google Play Store.
Retention/Efficacy: 10 users demonstrating a reduction in "cents deviation" over time (tracked via local analytics).
Revenue: Completion of at least one successful billing cycle after the 3-day trial.
There will be no offline mode
Explanation of execution" should be a single tutorial screen
The UI should clearly distinguish between being "flat" (below the note) and "sharp" (above the note) using different colors (e.g., yellow for flat, red for sharp, green for perfect). The PRD should define a tolerance range (e.g., +/- 5 cents) for a "successful" bend.
Use a high-quality clean electric guitar sample for the reference pitch. Hearing a natural guitar tone makes it easier for the user to match the timbre 
</project_details>

Follow these steps to create a comprehensive and well-organized document:

1. Divide the PRD into the following sections:
   a. Project Overview
   b. User Problem
   c. Functional Requirements
   d. Project Boundaries
   e. User Stories
   f. Success Metrics

2. In each section, provide detailed and relevant information based on the project description and answers to clarifying questions. Make sure to:
   - Use clear and concise language
   - Provide specific details and data as needed
   - Maintain consistency throughout the document
   - Address all points listed in each section

3. When creating user stories and acceptance criteria
   - List ALL necessary user stories, including basic, alternative, and edge case scenarios.
   - Assign a unique requirement identifier (e.g., US-001) to each user story for direct traceability.
   - Include at least one user story specifically for secure access or authentication, if the application requires user identification or access restrictions.
   - Ensure that no potential user interaction is omitted.
   - Ensure that each user story is testable.

Use the following structure for each user story:
- ID
- Title
- Description
- Acceptance Criteria

4. After completing the PRD, review it against this checklist:
   - Is each user story testable?
   - Are the acceptance criteria clear and specific?
   - Do we have enough user stories to build a fully functional application?
   - Have we included authentication and authorization requirements (if applicable)?

5. PRD Formatting:
   - Maintain consistent formatting and numbering.
   - Do not use bold formatting in markdown ( ** ).
   - List ALL user stories.
   - Format the PRD in proper markdown.

Prepare the PRD with the following structure:

```markdown
# Product Requirements Document (PRD) - {{app-name}}
## 1. Product Overview
## 2. User Problem
## 3. Functional Requirements
## 4. Product Boundaries
## 5. User Stories
## 6. Success Metrics
```

Remember to fill each section with detailed, relevant information based on the project description and our clarifying questions. Ensure the PRD is comprehensive, clear, and contains all relevant information needed for further product development.

The final output should consist solely of the PRD in the specified markdown format, which you will save in the file .ai/prd.md
