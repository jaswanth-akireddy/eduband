# EduBand: app overview for reviewers

A short write-up of what the app does, plus screenshots of every screen.
Screens were taken on 19 Dec 2026 from the `main` branch running in a
phone-sized browser (390 x 844). The student "Aarav", the teacher "Ms. Rao"
and every score shown are sample data.

## What it does

EduBand is a mobile app that helps school and college students get better at
speaking English. A student records themselves answering a short speaking task.
A few seconds later they get a score out of 100 across five skills, quotes from
their own speech as evidence, the exact mistakes they made with corrections,
and one thing to try next time.

Students are told to "communicate better" but rarely get specific, regular
feedback on how they speak. EduBand gives that feedback after every recording
and shows whether the student is improving over time.

**The loop**

1. Pick a guided task for your level, or record freely.
2. Speak for one to three minutes.
3. The app transcribes and scores the recording.
4. Read the report: what to fix, with your own words as proof.
5. Try again and watch your score change over time.

**Who it is for**

- **Students** (the main product): practise, get a report, track progress.
- **Teachers**: record a lesson and see delivery plus how much of the lesson plan was covered.
- **Parents**: a read-only view of their child's progress and how to help at home.
- **Professionals**: interview, presentation and workplace English practice.

One app; the role chosen on first launch decides which version you see, and it
can be switched later.

**Main features**

- Communication Index (0 to 100) with the change since the last session
- Two focus areas per report, each with a quote from the speech and one concrete tip
- "Fix these": up to five real mistakes, each with a correction and a reason
- Recommended next task aimed at the weakest skill
- Progress chart, best score, streak and full history
- Parental consent before any recording, raw audio deleted after analysis by default, export and delete all data
- Email and Google sign-in, works offline and syncs, light and dark themes

## How the score works

The Communication Index is the average of five skills.

| Skill | How it is scored | Based on |
|---|---|---|
| Fluency and delivery | Measured in code | Words per minute, filler words, long pauses |
| Clarity and articulation | Measured in code | How clearly the speech recogniser heard each word |
| Language and vocabulary | AI, against a rubric | Grammar, word choice, range of vocabulary |
| Structure and coherence | AI, against a rubric | Answers the task, clear order, linked ideas |
| Confidence and expression | AI, against a rubric | Hedging, hesitation, how directly points are made |

- Measured skills are instant and give the same answer every time.
- Scores are compared with norms for the student's level (middle school, high
  school, college). The AI rubric is anchored to CEFR levels (A2 to B1, B1 to
  B2, B2 to C1).
- The AI is told the task, so an answer that ignores the question is flagged as off topic.
- Every quote shown in a report is checked word for word against the
  transcript. Anything the AI made up is removed before the student sees it.
- If the AI cannot be reached, built-in rules score those three skills and the report says so.
- Too little speech (under 15 seconds or 25 words) is not scored; the student is asked to try again.

Built with Expo and React Native (Android and iOS), Supabase (database,
sign-in, and two server functions that hold the API keys), Deepgram for
speech-to-text, and Claude or Gemini for the rubric scoring. More detail in
[TECH_OVERVIEW.md](TECH_OVERVIEW.md) and [ASSESSMENT_REVIEW.md](ASSESSMENT_REVIEW.md).

## What is built and what is a prototype

| Area | Status | Notes |
|---|---|---|
| Student app: sign in, setup, consent, record, report, progress, privacy | Built | Works end to end. Screenshots were taken in demo mode with sample sessions. |
| Live speech-to-text and AI scoring | Built, not switched on | Code and server functions are written and tested offline. Going live needs API keys on the server and the paused Supabase project restored. |
| Teacher: analyse a lesson against the lesson plan | Prototype | Recording a lesson currently opens a fixed sample report. |
| Parent portal | Prototype | Read-only sample, not yet linked to a real student account. |
| Professional practice modules | Prototype | Module cards are shown but not wired to recording. |
| Language Lab wearable band | Concept | Preview of a planned hardware add-on (phase 2). |

## Questions for the reviewer

1. Is the report clear to a 13 to 17 year old? What would you cut or move higher?
2. Would you trust this score enough to show it to students and parents? What would make it more trustworthy?
3. We plan to perfect the student loop (record, feedback, retry, improve) before building the teacher and parent sides. Is that the right order?
4. Is anything in the consent and privacy flow likely to block a pilot with a school?

## All screens

Long screens are captured at full length. A test-only developer settings
screen (for entering API keys on the device) is left out.

### Getting started

| 01 Launch | 02 Choose your role | 03 Sign in |
|---|---|---|
| <img src="screens/01-launch.png" width="240"> | <img src="screens/02-choose-role.png" width="240"> | <img src="screens/03-sign-in.png" width="240"> |
| Shown while the app loads. | Student, teacher, parent or professional. | Email and password or Google. |

| 04 Student setup | 05 Parent or guardian consent | |
|---|---|---|
| <img src="screens/04-student-setup.png" width="240"> | <img src="screens/05-consent.png" width="240"> | |
| Name, school code and level; the level sets the scoring norms. | Required before any recording. | |

### Student: practise

| 06 Home, first visit | 07 Home | 08 Guided tasks |
|---|---|---|
| <img src="screens/06-home-first-visit.png" width="240"> | <img src="screens/07-home.png" width="240"> | <img src="screens/08-guided-tasks.png" width="240"> |
| Invites the first session. | Latest score, change, key skills, next focus, recent sessions. | Tasks for the student's level, tagged with skills. |

| 09 Record | 10 Recording | 11 Analysing |
|---|---|---|
| <img src="screens/09-record-ready.png" width="240"> | <img src="screens/10-recording.png" width="240"> | <img src="screens/11-processing.png" width="240"> |
| Task, target time, record button, tip. | Timer, progress to target, level meter. | Transcribe, measure, score, write. The engine line is a developer note. |

| 12 Report (full length) | | |
|---|---|---|
| <img src="screens/12-report.png" width="240"> | | |
| Score, focus areas with quotes and tips, mistakes to fix, five skills, strengths, next task, transcript. | | |

### Student: track and control

| 13 Progress | 14 Language Lab | 15 Privacy and data | 16 Profile |
|---|---|---|---|
| <img src="screens/13-progress.png" width="200"> | <img src="screens/14-language-lab.png" width="200"> | <img src="screens/15-privacy.png" width="200"> | <img src="screens/16-profile.png" width="200"> |
| Score over time, sessions, best, streak, history. | Concept preview of the wearable band. | Consent, keep raw audio (off by default), export, delete all. | Theme, account links, log out. |

### Teacher (prototype)

| 18 Teacher home | 19 Sessions | 20 Record a lesson |
|---|---|---|
| <img src="screens/18-teacher-home.png" width="240"> | <img src="screens/19-teacher-sessions.png" width="240"> | <img src="screens/20-teacher-record.png" width="240"> |
| Record, attach materials, recent lessons, weekly averages. | Every lesson with delivery and coverage. | Records the lesson. |

| 21 Teaching report | 22 Teacher profile | |
|---|---|---|
| <img src="screens/21-teaching-report.png" width="240"> | <img src="screens/22-teacher-profile.png" width="240"> | |
| Delivery, topics covered, missed or rushed, plan for next time. | Switch role or log out. | |

### Parent and professional (prototypes)

| 23 Parent portal | 24 Professional home |
|---|---|
| <img src="screens/23-parent-portal.png" width="240"> | <img src="screens/24-professional-home.png" width="240"> |
| Child's score, what is going well, how to help at home. | Interview, presentation, workplace and client practice. |

### Dark theme

| 25 Home, dark | 26 Report, dark |
|---|---|
| <img src="screens/25-dark-home.png" width="240"> | <img src="screens/26-dark-report.png" width="240"> |
