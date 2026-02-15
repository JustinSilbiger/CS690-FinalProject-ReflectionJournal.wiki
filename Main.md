# CS690 Final Project: Reflection Journal Wiki

## Scenario: A Day in the Life of Amelia 

Morning

Amelia starts her morning routine with a cup of coffee and a moment of quiet reflection. “What went well yesterday?” she wonders, flipping through her blank journal. She’s tried to make journaling a habit, but it often feels unstructured, and she doesn’t know where to begin.

Late Morning

During a coffee break, Amelia chats with her coworker, who mentions a new mindfulness practice they’ve started. “I write down one good thing and one thing I’d like to improve each day,” they say. Amelia nods, thinking it sounds helpful but worries about keeping it consistent.

Lunch

At lunch, Amelia feels frustrated after a rushed meeting. She wishes she had a way to log these moments to track patterns and identify ways to handle stress better. “I should reflect more on how I respond to situations,” she thinks.

Afternoon

Later, Amelia completes a challenging work task and feels proud. She wants to celebrate the small win but doesn’t have a system to log her achievements. “If I could see a record of my progress, I’d feel more motivated,” she mutters.

Evening

At the end of the day, Amelia feels like she’s rushing through life without stopping to reflect. “If I had a tool to guide my reflections and track patterns over time, I’d feel more grounded,” she resolves, eager to start a daily reflection habit.

## Business Requirements

### Purpose

A .NET C# console application that guides users through **daily journaling** with simple prompts, helping them **build a reflection habit** and **track personal growth** over time.

### Problem

- Users **don't know where to start** with journaling.
- They **can't stay consistent** without structure.
- They have no way to **track stressful moments** or **spot patterns**.
- They can't **record wins** or **look back** at their progress.

### Solution

- **Guide reflection** with console prompts instead of a blank page.
- Let users **log one good thing and one thing to improve** daily.
- **Log moments** with optional mood tags and **detect patterns** over time.
- **Record achievements** and **view past entries** to track growth.

### Outcomes

Users stay **consistent**, feel more **in control**, and stay **motivated** by seeing their progress and patterns over time.

## Use Cases

### UC1: Navigation
- FR1.1: The app shall show a menu when the app starts.  

- FR1.2: The menu shall include:
  - Morning Reflection
  - Daily Check-in
  - Log a Moment
  - Reflection
  - Achievements & Small Wins
  - Progress, Patterns & Old Entries
  - Edit Today's Entry  

- FR1.3: Choosing any option shall open today’s journal entry or create one if it does not exist.  

- FR1.4: The menu shall show past achievements again on their anniversary.  

- NFR1.1: The app's menu should be structured and easy to understand.

### UC2: Morning Reflection

- FR2.1: When selected, the app shall ask, "What went well yesterday?"  

- FR2.2: The app shall allow the user to enter their Morning Reflection and save their response.

- NFR2.1: The app's Morning Reflection should be a clear starting point and encourage building a journaling habit.

### UC3: Daily Check-in

- FR3.1: When selected, the app shall ask the user to enter one good thing and one thing to improve.  

- FR3.2: The app shall allow the user to enter their Daily Check-in and save their response.

- NFR3.1: The app's Daily Check-in shall promote mindfulness and encourage consistency.  

### UC4: Log a Moment

- FR4.1: When selected, the app shall let the user describe a moment, choose a mood, and explain how they responded.  

- FR4.2: The app shall allow the user to log their Moment and save their response.  


### UC5: Reflection

- FR5.1: When selected, the app shall let the user reflect on a previously logged moment (i.e. UC4).  

- FR5.2: The app shall allow the user to enter their Reflection and save their response.

- NFR5.1: Reflections shall be focused on how to better respond to what happened in a moment (i.e. UC4).  


### UC6: Achievements & Small Wins

- FR6.1: The app shall let users record an Achievement or Small win.  

- FR6.2: The app shall allow the user to enter their Achievement or Small Win and save their response.

- NFR6.1: Logging achievements shall be made motivating.  


### UC7: Progress, Patterns & Old Entries
- FR7.1: When selected, the app shall show past entries, moments, and achievements.  

- FR7.2: The app shall let users filter entries by date, mood, or type.  

- FR7.3: The app shall show pattern summaries (e.g. monthly mood heat map or journaling hot streaks).  

- NFR7.1: Summaries shall be easy to read and understand.  


### UC8: Edit Today's Entry

- FR8.1: When selected, the app shall show today’s journal entry.  

- FR8.2: The app shall let the user change any part of today’s entry.  

- FR8.3: The app shall allow the user to save their edited response.


