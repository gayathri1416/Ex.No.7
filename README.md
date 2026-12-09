# Exno.7-Develop a prompt-based application tailored to their personal needs, fostering creativity and practical problem-solving skills while leveraging the capabilities of large language models.

# Date: 9.12.2026
# Register no. 212225040092
# Aim: To develop a prompt-based application using ChatGPT - To demonstrate how to create a prompt-based application to organize daily tasks, showing the progression from simple to more advanced prompt designs and their corresponding outputs.

# Explanation: 
Prompt:
"Design a personal productivity assistant that can help manage daily tasks, schedule reminders, suggest wellness tips, and answer general queries. The assistant should interact using natural language and be adaptable to the user’s changing preferences over time."
Procedure:
1. Define the core requirements of a personal productivity assistant.
2. Identify and construct appropriate prompts for each task using an LLM (e.g., ChatGPT).
3. Simulate natural user interaction through a simple interface or command-line system.
4. Collect feedback or inputs from users and adapt responses accordingly.
5. (Optional) Integrate basic memory to simulate preference adaptation.
EXPECTED OUTPUT: - (attached the drive link)
Output (Example Response by LLM):
Personal Productivity Assistant Features:
1. Daily Task Manager:
o Accept tasks via natural language (e.g., "Remind me to call mom at 6 PM").
o Organize tasks by priority and deadline.
o Provide daily summaries and pending items.
2. Smart Scheduler:
o Schedule events and set reminders using contextual understanding.
o Notify user of overlapping appointments or free time slots.
3. Wellness Tips Generator:
o Suggest daily wellness advice (hydration, exercise, screen-time breaks).
o Adapt suggestions based on past user preferences and responses.

### 1. Personal Productivity Assistant – Main Features

**A. Daily Task Manager**

- Accepts tasks through natural language.
- Organizes tasks based on priority.
- Categorizes tasks as academic, personal, or professional.
- Identifies completed and pending tasks.
- Generates daily task summaries.

**B. Smart Scheduler**

- Helps users prepare daily and weekly schedules.
- Organizes activities according to time.
- Identifies overlapping activities.
- Suggests suitable time slots for pending tasks.
- Helps users maintain a proper timetable.

**C. Wellness Tips Generator**

- Suggests healthy habits and daily wellness tips.
- Provides reminders to drink water.
- Suggests regular breaks during study or work.
- Encourages physical activities and proper sleep.
- Generates simple stress-management suggestions.

**D. General Query Assistant**

- Answers general questions.
- Helps students understand academic concepts.
- Provides explanations and suggestions.
- Supports natural language conversations.

## PROMPT DESIGN AND IMPLEMENTATION

Different levels of prompt engineering can be used to improve the performance of the productivity assistant.

### 1. Simple Prompt (Zero-Shot Prompting)

A simple prompt directly asks ChatGPT to perform a task without providing examples.

**Prompt:**

"Create a daily timetable for a college student who wants to manage studies, assignments, and personal activities."

**Expected Output:**

ChatGPT generates a basic daily timetable.

| Time | Activity |
|---|---|
| 6:00 AM – 7:00 AM | Wake up and exercise |
| 7:00 AM – 8:00 AM | Get ready for college |
| 9:00 AM – 4:00 PM | College activities |
| 5:00 PM – 6:00 PM | Complete assignments |
| 6:00 PM – 7:00 PM | Study and revision |
| 7:00 PM – 8:00 PM | Personal activities |
| 9:00 PM – 10:00 PM | Review and prepare for tomorrow |

### 2. Role-Based Prompting

Role-based prompting assigns a specific role to ChatGPT to generate more relevant responses.

**Prompt:**

"Act as my personal productivity assistant. Help me organize my college assignments, examination preparation, project work, and personal activities. Give me a well-organized daily schedule."

**Expected Output:**

ChatGPT acts as a personal assistant and organizes activities based on their importance.

**Priority List:**
1. Complete pending college assignments.
2. Prepare for upcoming examinations.
3. Work on project development.
4. Revise previously studied topics.
5. Spend time on personal activities.

### 3. Context-Based Prompting

Context-based prompting provides background information so that ChatGPT can generate responses according to the user's situation.

**Prompt:**

"I am a second-year Computer Science Engineering student. I attend college during the daytime and need to prepare for examinations while completing programming assignments. Create a realistic study schedule for me."

**Expected Output:**

ChatGPT generates a personalized timetable considering college hours, academic activities, and examination preparation.

| Time | Task |
|---|---|
| 6:00 AM – 7:00 AM | Morning preparation |
| 7:00 AM – 8:00 AM | Study difficult subjects |
| 9:00 AM – 4:00 PM | College |
| 5:00 PM – 6:00 PM | Programming practice |
| 6:00 PM – 7:00 PM | Assignment completion |
| 7:00 PM – 8:00 PM | Break and personal activities |
| 8:00 PM – 9:00 PM | Examination preparation |
| 9:00 PM – 9:30 PM | Plan the next day |

### 4. Advanced Prompt (Structured Prompting)

Advanced prompting provides multiple instructions and specifies the expected response format.

**Prompt:**

"Act as an intelligent personal productivity assistant.

My requirements are:
1. Organize my daily tasks.
2. Classify tasks into High, Medium, and Low priority.
3. Prepare a timetable based on deadlines.
4. Identify pending tasks.
5. Suggest daily wellness tips.
6. Provide a summary at the end.

Display the result using tables and bullet points. Keep the suggestions simple and practical."

**Expected Output:**

**Daily Task Management**

| Task | Priority | Status |
|---|---|---|
| Complete Java assignment | High | Pending |
| Prepare for AI examination | High | In Progress |
| Practice React | Medium | Pending |
| Organize study materials | Low | Pending |

**Daily Wellness Suggestions:**
- Drink sufficient water throughout the day.
- Take a short break after every study session.
- Avoid excessive screen time.
- Maintain a regular sleep schedule.

**Daily Summary:**

Three important activities should be completed today. Focus on high-priority academic tasks first and complete the remaining activities according to available time.

### 5. Adaptive Prompting (Preference-Based Prompting)

Adaptive prompting allows the assistant to modify its responses based on user feedback and preferences.

**Prompt:**

"Act as my personal assistant. I prefer studying in the evening and practicing programming in the morning. Whenever I provide new tasks, organize them according to these preferences. If I say that I have less time, create a shorter and more practical schedule."

**Expected Output:**

ChatGPT adjusts the timetable based on the user's preferences.

- Morning: Programming practice.
- Afternoon: College activities.
- Evening: Examination preparation.
- Night: Assignment review and next-day planning.

If the user requests a shorter schedule, ChatGPT reduces the number of activities and focuses on important tasks.

## MAIN APPLICATION PROMPT

The following is the complete prompt used to create the Personal Productivity Assistant.

**Prompt:**

"Design a Personal Productivity Assistant that helps users manage their everyday activities efficiently.

The assistant should perform the following functions:

1. Accept daily tasks using natural language.
2. Organize tasks based on priority and deadlines.
3. Create daily and weekly schedules.
4. Identify overlapping activities.
5. Provide daily wellness suggestions.
6. Answer general and academic questions.
7. Generate summaries of completed and pending tasks.
8. Adapt responses according to user preferences and feedback.

The assistant should communicate in simple natural language, provide structured responses, and behave like an intelligent personal assistant."

## PROCEDURE

**Step 1: Define Requirements**

Identify the main requirements of the personal productivity assistant, such as task management, scheduling, wellness suggestions, and answering general queries.

**Step 2: Open ChatGPT**

Open ChatGPT using a web browser and start a new conversation.

**Step 3: Create Basic Prompts**

Enter simple prompts to generate daily timetables and organize personal activities.

**Step 4: Apply Prompt Engineering Techniques**

Use zero-shot, role-based, context-based, structured, and adaptive prompting techniques to improve the quality of responses.

**Step 5: Test Task Management**

Provide sample instructions such as:

"Add a task to complete my Java assignment by tomorrow and mark it as high priority."

Observe how ChatGPT organizes the task.

**Step 6: Test Smart Scheduling**

Enter multiple activities and ask ChatGPT to arrange them according to their deadlines and available time.

**Step 7: Test Wellness Suggestions**

Enter a prompt such as:

"Suggest five healthy habits that I can follow during my examination preparation."

Observe the generated wellness suggestions.

**Step 8: Test Preference Adaptation**

Provide feedback about preferred study timings and ask ChatGPT to modify the timetable accordingly.

**Step 9: Evaluate the Results**

Check whether the assistant generates relevant, organized, and useful responses for the given prompts.

## EXPECTED OUTPUT
<img width="3600" height="2700" alt="image" src="https://github.com/user-attachments/assets/8a6f98e9-5794-43ee-aa6e-03d6534913f6" />

### Example Response by LLM – Personal Productivity Assistant

**1. Daily Task Manager**

User Input:

"I have to complete my Java assignment, prepare for an AI examination, and practice React today."

LLM Output:

Your tasks have been organized according to priority.

| Task | Priority | Suggested Time |
|---|---|---|
| Java Assignment | High | 1 Hour |
| AI Examination Preparation | High | 2 Hours |
| React Practice | Medium | 1 Hour |

**2. Smart Scheduler**

User Input:

"Prepare a timetable for completing all my tasks today."

LLM Output:

| Time | Activity |
|---|---|
| 5:00 PM – 6:00 PM | Java Assignment |
| 6:00 PM – 6:15 PM | Break |
| 6:15 PM – 8:15 PM | AI Examination Preparation |
| 8:15 PM – 9:00 PM | Dinner |
| 9:00 PM – 10:00 PM | React Practice |

**3. Wellness Tips Generator**

User Input:

"Give me wellness tips for a student who studies for long hours."

LLM Output:

1. Drink enough water.
2. Take regular breaks.
3. Maintain proper posture.
4. Exercise for at least 20–30 minutes.
5. Get 7–9 hours of sleep.

**4. General Query Assistant**

User Input:

"Explain Artificial Intelligence in simple words."

LLM Output:

Artificial Intelligence (AI) is a technology that enables computers and machines to perform tasks that normally require human intelligence, such as learning, problem-solving, decision-making, and understanding language.

**5. Daily Summary Generator**

User Input:

"Generate my daily productivity summary."

LLM Output:

**Daily Productivity Report**

- Total tasks planned: 3
- High-priority tasks: 2
- Medium-priority tasks: 1
- Completed tasks: Based on user updates.
- Pending tasks: Based on user updates.

<img width="1024" height="1024" alt="image" src="https://github.com/user-attachments/assets/4222cf46-d72d-49f2-b816-004e090d3d93" />


## RESULT

Thus, a prompt-based Personal Productivity Assistant was successfully designed using ChatGPT. Different prompt engineering techniques, including zero-shot, role-based, context-based, structured, and adaptive prompting, were demonstrated.

The experiment helped us understand how Large Language Models can be used to organize daily activities, manage academic tasks, prepare schedules, generate wellness suggestions, and answer general queries.

It also demonstrated how effective prompt design improves the relevance, accuracy, and usefulness of AI-generated responses in solving real-world problems.


# Result: 
```
The lab exercise resulted in the creation of a prototype concept for a personal assistant powered by large language models. Students were able to:
 Understand how to tailor LLM prompts to real-life applications.
 Foster creativity by designing features suited to their personal or academic lives.
 Learn prompt engineering techniques for optimal interaction with AI tools.
 Experience the versatility and utility of generative AI in solving everyday problems.
```
