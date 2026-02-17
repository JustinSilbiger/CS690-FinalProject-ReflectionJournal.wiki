# CS690 Final Project: Reflection Journal Wiki

## Scenario: A Day in the Life of Amelia 

Morning

Amelia starts her morning routine with a cup of coffee and a moment of quiet reflection. "What went well yesterday?" she wonders, flipping through her blank journal. She's tried to make journaling a habit, but it often feels unstructured, and she doesn't know where to begin.

Late Morning

During a coffee break, Amelia chats with her coworker, who mentions a new mindfulness practice they've started. "I write down one good thing and one thing I'd like to improve each day," they say. Amelia nods, thinking it sounds helpful but worries about keeping it consistent.

Lunch

At lunch, Amelia feels frustrated after a rushed meeting. She wishes she had a way to log these moments to track patterns and identify ways to handle stress better. "I should reflect more on how I respond to situations," she thinks.

Afternoon

Later, Amelia completes a challenging work task and feels proud. She wants to celebrate the small win but doesn't have a system to log her achievements. "If I could see a record of my progress, I'd feel more motivated," she mutters.

Evening

At the end of the day, Amelia feels like she's rushing through life without stopping to reflect. "If I had a tool to guide my reflections and track patterns over time, I'd feel more grounded," she resolves, eager to start a daily reflection habit.

## Business Requirements

Develop a reflection journal application that guides users through structured daily prompts (morning reflection, daily check-in, moment logging, and follow-up reflection), lets them record achievements and small wins, and provides access to past entries with filtering and readable pattern summaries so users can build a consistent journaling habit, identify mood/stress trends, and track personal growth over time.

## Use Cases

### UC1: Start Reflection Session
Priority: High  
Why? This is entry point to reflection activities, without it, users cannot access any journaling functionality.

- [FR1.1: The app shall allow the user to start or resume today's reflection session.](https://github.com/JustinSilbiger/CS690-FinalProject-ReflectionJournal/issues/1)  
  Priority: High  
  Why? Required to begin any journaling activity.

- [FR1.2: If today's journal entry does not exist, the app shall create it; otherwise it shall load it.](https://github.com/JustinSilbiger/CS690-FinalProject-ReflectionJournal/issues/2)  
  Priority: High  
  Why? Ensures users never lose their entry and pick up where they left off.

- [FR1.3: The app shall present a main menu that lets the user choose a reflection activity.](https://github.com/JustinSilbiger/CS690-FinalProject-ReflectionJournal/issues/3)  
  Priority: High  
  Why? The navigation hub that connects users to features.
  - Morning Reflection
  - Daily Check-in
  - Log a Moment
  - Reflection
  - Achievements & Small Wins
  - Progress, Patterns & Old Entries
  - Edit Today's Entry  

- [NFR1.1: Users can reach any activity in ≤2 selections from launch.](https://github.com/JustinSilbiger/CS690-FinalProject-ReflectionJournal/issues/5)  
  Priority: Medium  
  Why? Improves usability and encourages habit formation.

### UC2: Morning Reflection
Priority: High  
Why? A core feature mentioned in the business requirements and the scenario's opening scene.

- [FR2.1: When selected, the app shall ask, "What went well yesterday?"](https://github.com/JustinSilbiger/CS690-FinalProject-ReflectionJournal/issues/6)  
  Priority: High  
  Why? Initiates the morning reflection flow.

- [FR2.2: The app shall allow the user to enter their Morning Reflection and save their response.](https://github.com/JustinSilbiger/CS690-FinalProject-ReflectionJournal/issues/7)  
  Priority: High  
  Why? Data persistence.

- [NFR2.1: The app's Morning Reflection should be a clear starting point and encourage building a journaling habit.](https://github.com/JustinSilbiger/CS690-FinalProject-ReflectionJournal/issues/8)  
  Priority: Medium  
  Why? Improves user experience and habit adoption.

### UC3: Daily Check-in
Priority: High  
Why? Mindfulness feature directly mentioned in Amelia's coworker conversation scenario.

- [FR3.1: When selected, the app shall ask the user to enter one good thing and one thing to improve.](https://github.com/JustinSilbiger/CS690-FinalProject-ReflectionJournal/issues/9)  
  Priority: High  
  Why? Directly mentioned in Amelia's coworker conversation scenario.

- [FR3.2: The app shall allow the user to enter their Daily Check-in and save their response.](https://github.com/JustinSilbiger/CS690-FinalProject-ReflectionJournal/issues/10)  
  Priority: High  
  Why? Data persistence.

- [NFR3.1: The app's Daily Check-in shall promote mindfulness and encourage consistency.](https://github.com/JustinSilbiger/CS690-FinalProject-ReflectionJournal/issues/11)  
  Priority: Medium  
  Why? A UX goal meant to boost engagement.

### UC4: Log a Moment
Priority: High  
Why? Designed to capture emotional moments and stress patterns, as mentioned in Amelia's lunch scenario.

- [FR4.1: When selected, the app shall let the user describe a moment, choose a mood, and explain how they responded.](https://github.com/JustinSilbiger/CS690-FinalProject-ReflectionJournal/issues/12)  
  Priority: High  
  Why? Captures data needed for mood tracking and pattern analysis.

- [FR4.2: The app shall allow the user to log their Moment and save their response.](https://github.com/JustinSilbiger/CS690-FinalProject-ReflectionJournal/issues/13)  
  Priority: High  
  Why? Data persistence.

### UC5: Reflection
Priority: Medium  
Why? Valuable for self-improvement, but depends on UC4 being completed first.

- [FR5.1: When selected, the app shall let the user reflect on a previously logged moment (i.e. UC4).](https://github.com/JustinSilbiger/CS690-FinalProject-ReflectionJournal/issues/14)  
  Priority: Medium  
  Why? Depends on UC4; requires logged moments to exist first.

- [FR5.2: The app shall allow the user to enter their Reflection and save their response.](https://github.com/JustinSilbiger/CS690-FinalProject-ReflectionJournal/issues/15)  
  Priority: High  
  Why? Data persistence.

- [NFR5.1: Reflections shall be focused on how to better respond to what happened in a moment (i.e. UC4).](https://github.com/JustinSilbiger/CS690-FinalProject-ReflectionJournal/issues/16)  
  Priority: Low  
  Why? Design guideline for prompt framing.

### UC6: Achievements & Small Wins
Priority: Medium  
Why? Mentioned in Amelia's afternoon scenario; supports motivation but not part of core journaling loop.

- [FR6.1: The app shall let users record an Achievement or Small win.](https://github.com/JustinSilbiger/CS690-FinalProject-ReflectionJournal/issues/17)  
  Priority: Medium  
  Why? Enhances engagement but not essential to basic journaling.

- [FR6.2: The app shall allow the user to enter their Achievement or Small Win and save their response.](https://github.com/JustinSilbiger/CS690-FinalProject-ReflectionJournal/issues/18)  
  Priority: Medium  
  Why? Data persistence.

- [FR6.3: The menu shall show past achievements again on their anniversary.](https://github.com/JustinSilbiger/CS690-FinalProject-ReflectionJournal/issues/4)  
  Priority: Low  
  Why? Nice-to-have enhancement; not core functionality.

- [NFR6.1: Logging achievements shall be made motivating.](https://github.com/JustinSilbiger/CS690-FinalProject-ReflectionJournal/issues/19)  
  Priority: Low  
  Why? UX polish goal.

### UC7: Progress, Patterns & Old Entries
Priority: Medium  
Why? Mentioned in Amelia's evening scenario; requires accumulated data to be meaningful.

- [FR7.1: When selected, the app shall show past entries, moments, and achievements.](https://github.com/JustinSilbiger/CS690-FinalProject-ReflectionJournal/issues/20)  
  Priority: Medium  
  Why? Enables users to review history.

- [FR7.2: The app shall let users filter entries by date, mood, or type.](https://github.com/JustinSilbiger/CS690-FinalProject-ReflectionJournal/issues/21)  
  Priority: Low  
  Why? Enhancement for navigating entries; basic viewing works without filters.

- [FR7.3: The app shall show pattern summaries (e.g. monthly mood heat map or journaling hot streaks).](https://github.com/JustinSilbiger/CS690-FinalProject-ReflectionJournal/issues/22)  
  Priority: Low  
  Why? Advanced analytics; requires significant data accumulation.

- [NFR7.1: Summaries shall be easy to read and understand.](https://github.com/JustinSilbiger/CS690-FinalProject-ReflectionJournal/issues/23)  
  Priority: Medium  
  Why? Confusing summaries lose their value.

### UC8: Revise Today's Journal (Update Existing Entry)
Priority: Medium  
Why? Supports error correction; users can work around it by adding new entries.

- [FR8.1: When selected, the app shall load today's previously saved journal entry (if it exists).](https://github.com/JustinSilbiger/CS690-FinalProject-ReflectionJournal/issues/24)  
  Priority: Medium  
  Why? Required to enable the edit workflow.

- [FR8.2: The app shall let the user change any part of today's entry.](https://github.com/JustinSilbiger/CS690-FinalProject-ReflectionJournal/issues/25)  
  Priority: Medium  
  Why? Enables corrections and additions to entries.

- [FR8.3: The app shall allow the user to save their edited response.](https://github.com/JustinSilbiger/CS690-FinalProject-ReflectionJournal/issues/26)  
  Priority: Medium  
  Why? Data persistence.

## Constraints:

- User Interface: The application must be console-based.
- Version: The application must use the latest .NET version (.NET 10).

## Prototype:

<img width="380" height="1094" alt="prototype" src="https://github.com/user-attachments/assets/f1678c51-4701-444a-b297-ed86a794d134" />