# Cognitive Fitness Coach

A web application that helps knowledge workers and students rebuild and strengthen their ability to focus deeply through progressive training.

## Core Concept

Just like physical fitness, cognitive fitness atrophies without regular exercise. This app treats deep focus as a trainable skill, providing structured plans that gradually increase capacity over time.

## Target Users

- Knowledge workers experiencing burnout or diminished focus
- Students building study habits
- Anyone looking to reclaim their ability to do deep, meaningful work

## Tech Stack

- **Frontend:** SvelteKit
- **Database:** SQLite via Bun
- **Authentication:** Lucia
- **Hosting:** TBD

---

## Features

### 1. Onboarding Assessment

Users complete a quick assessment to establish their baseline:

- Current focus capacity (15 / 25 / 45 / 60 / 90 minutes)
- Weekly commitment (3-7 days per week)
- Preferred rest day pattern (every other day, weekends, custom)

The app generates a personalized starting plan based on their answers.

### 2. Training Plans

Structured plans with built-in rest days:

- **Work days:** Scheduled focus sessions at the user's current level
- **Rest days:** Intentional recovery (can optionally do a session if desired)
- **Progressive overload:** Every 2-3 weeks, the app suggests increasing either duration or frequency

Example progression path:

- Weeks 1-2: 25 min sessions, 4 days/week
- Weeks 3-4: 45 min sessions, 4 days/week
- Weeks 5-6: 45 min sessions, 5 days/week
- Weeks 7-8: 60 min sessions, 5 days/week

### 3. Dashboard

The main screen users see daily:

- **Today's status:** Work day or rest day, with session details
- **Start session button:** Always available (even on rest days)
- **Week view:** 7-day visualization of completed, scheduled, and rest days
- **Quick stats:** Current streak, sessions this week, total focus time

### 4. Focus Session Timer

A distraction-free timer screen:

- Clean countdown display
- Pause functionality
- Option to end early (with confirmation)
- Full-screen mode to minimize distractions

### 5. Session Completion

After finishing a session:

- Completion celebration/acknowledgment
- Difficulty rating (Easy / Just Right / Challenging)
- Optional notes field for reflection
- Return to dashboard

### 6. Session History

Calendar-based view of all past sessions:

- Month view with sessions marked
- Click any session to see details (duration, rating, notes)
- Filter by completed/missed
- Aggregate stats: total sessions, total hours, longest streak, average difficulty

### 7. Progression System

Gradual increases in training load:

- App tracks weeks completed at current level
- Prompts user when ready to progress
- Shows comparison: current plan vs. proposed plan
- User can accept, postpone, or customize the progression
- Manual "level up" option in settings for self-directed users

### 8. Settings

User controls:

- View/edit current plan
- Adjust rest day schedule
- Trigger manual progression
- Account management

---

## Data Model

### Users

Managed by Lucia

### User Plans

- Focus duration (minutes)
- Days per week
- Work days schedule
- Current progression week
- Active status

### Work Sessions

- Scheduled date
- Planned vs. actual duration
- Rest day flag
- Completion timestamp
- Difficulty rating
- Notes

### Progressions

- Historical record of plan changes
- From/to duration and frequency
- Timestamp

---

## Future Considerations

Features to potentially add after MVP:

- **Cognitive variety:** Different session types (reading, writing, problem-solving)
- **Difficulty progression:** Track material difficulty, not just duration
- **Distraction tracking:** Log what pulled you away from sessions
- **Weekly reviews:** Reflection prompts on what worked/didn't
- **Social/accountability:** Share progress with a friend or group
- **Mobile app:** Native apps for iOS/Android
- **Integrations:** Calendar blocking, focus mode triggers

---

## Design Principles

1. **Low cognitive load:** The app itself should not add mental burden
2. **Rest is training:** Recovery days are part of the plan, not failures
3. **Progress over perfection:** Consistency matters more than intensity
4. **Flexibility within structure:** Guided plans with room for user autonomy
5. **Honest feedback:** Show real progress, acknowledge struggles
