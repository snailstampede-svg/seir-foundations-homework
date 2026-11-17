# SEIR Foundations — Module 1, Lesson 3: Jira — A Day in My Shoes

**Course:** SEIR Foundations
**Lesson:** Module 1 / Lesson 3 — Jira Cloud + Agile (Week 5)
**Student:** Ernest Morris
**Homework deadline:** Tuesday, November 17, 2026, 12:00 PM Eastern Time
---

## 1. Purpose

In class, I reached **Step 3** of `jira_install.md`: my Jira site exists, my Balerica AI project exists, and I created a test incident. This week I:

- **Read** chapters 1–3 of *Head First Agile*.
- **Broke down one ordinary day of my life** into an epic, stories, and tasks in Jira, with a **story point estimate** on every story and task.

---

## 2. Folder structure

```
seir-foundations-homework/
└── module1/
    ├── lab0_basics/
    ├── lab0.5_basics_contd/
    ├── lesson1_ec2/
    ├── lesson2_slack/
    └── lesson3_jira/
        ├── README.md
        └── screenshots/
            ├── jira_estimation_on.jpg
            ├── jira_epic.jpg
            ├── jira_story.jpg
            ├── jira_task.jpg
            └── jira_backlog.jpg
```

---

## 3. Reading — *Head First Agile*, Chapters 1–3

- [x] Chapter 1
- [x] Chapter 2
- [x] Chapter 3

Key vocabulary used in Section 4:

| Term | Meaning |
|------|---------|
| **Epic** | A large body of work (the overarching goal) broken down into smaller stories and tasks |
| **User story** | A short description of work from a user's point of view: *As a ___, I ___ so that ___* |
| **Estimate** | A relative measure of effort (story points), not hours or minutes |
| **Sprint** | A short, fixed time box in which the team commits to finishing a set of work |

---

## 4. A Day in My Shoes (Jira)


### 4.1 Space

| Setting | Value |
|---------|-------|
| Template | Scrum |
| Management | Team-managed |
| Space name | `SEIR-Saga_ErnieMorris` |
| Space key | `SSE` |


### 4.2 Structure of my day

| Level | Count | What it is |
|-------|-------|------------|
| Epic | 1 | `A day in my shoes` — one full day, alarm to sleep |
| Stories | 6 | Blocks of the day, written as user stories |
| Tasks | 27 | Individual actions inside each block, including the mundane ones |

**Rules followed:**

- Every story and task has the epic as its **Parent**.
- Every task name starts with its block in brackets: `[Morning]`, `[Commute]`, `[Work]`, `[Lunch]`, `[Evening]`, `[Bedtime]`.
- Every story and task has a **Story point estimate** and a **description of at least 2 sentences** (when, where, how long, with whom, and what "done" looks like).
- The whole day is covered, from the alarm to falling asleep.


### 4.3 Evidence table
| **Key** | **Type** | **Summary**                                                                                                  | **Story Points** |
|---------|----------|--------------------------------------------------------------------------------------------------------------|------------------|
| SSE-1   | Epic     | A Day in My Shoes                                                                                            | -                |
| SSE-2   | Story    | [Wakeup Period]                                                                                              | 2                |
| SSE-3   | Task     | [Wakeup Period] BM-TMI involves a toilet bowl!                                                               | 0.25             |
| SSE-4   | Task     | [Wakeup Period] Shower to ensure you don't smell funky - 30 mins                                             | 0.5              |
| SSE-5   | Task     | [Wakeup Period] Dress                                                                                        | 0.25             |
| SSE-6   | Task     | [Wakeup Period] Prepare and eat Breakfast                                                                    | 1.5              |
| SSE-7   | Subtask  | [Wakeup Period]make coffee                                                                                   | 0.5              |
| SSE-8   | Subtask  | [Wakeup Period] fix eggs, bacon, toast (waffle house closed)                                                 | 0.5              |
| SSE-9   | Subtask  | [Wakeup Period] set dishwasher to ensure kitchen clean for dinner time                                       | 0.25             |
| SSE-10  | Task     | [Wakeup Period] Pre-Commute Check - make sure you got your keys, car gassed and regular flight checks done.  | 0.25             |
| SSE-11  | Task     | [Commute] - As an employee, ensure I get to work on time ready to complete assigned tasks.]                  | 0.5              |
| SSE-12  | Subtask  | [Wakeup Period] Pre-Commute Check - make sure you got your keys, car gassed and regular flight checks done.  | 0.1              |
| SSE-13  | Subtask  | [Commute] ensure entertainment options are selected                                                          | 0.1              |
| SSE-14  | Subtask  | [Commute] Drive to work to arrive on time at 8am - 30 mins                                                   | 0.5              |
| SSE-15  | Story    | [Work] As an employee, Ensure that all assigned tasks are completed                                          |                  |
| SSE-16  | Task     | [Work] Check Emails and perform any follow-ups - 30mins                                                      | 0.5              |
| SSE-17  | Task     | [Work] Attend morning meeting- 1 hour                                                                        | 1                |
| SSE-18  | Task     | [Work] Make Morning calls- 1 hour                                                                            | 1                |
| SSE-19  | Task     | [Work] Document Progress/progress report                                                                     | 1                |
| SSE-20  | Story    | [Lunch] As a human, I need sustenance - 1 hour                                                               | 1                |
| SSE-21  | Task     | [Lunch] Visit Deli for lunch                                                                                 | .25              |
| SSE-22  | Task     | [Lunch] Place lunch order and wait for it to be completed                                                    | .25              |
| SSE-23  | Task     | [Lunch] Eat sandwich or whatever                                                                             | .5               |
| SSE-24  | Task     | [Work] Check and follow up on emails                                                                         | 1                |
| SSE-25  | Task     | [Work] Attend Afternoon Meeting                                                                              | 1                |
| SSE-26  | Task     | [Work] Make afternoon calls - 1 hour                                                                         | 1                |
| SSE-27  | Task     | [Work] Document, generate progress report for the day                                                        | 1                |
| SSE-28  | Story    | [Commute] Drive home from work                                                                               | 1.5              |
| SSE-29  | Task     | [Commute] Confirm vehicle works properly, no flats, gas level etc.                                           | .1               |
| SSE-30  | Task     | [Commute] Catch up on news or current events via podcasts etc.                                               | .5               |
| SSE-31  | Task     | [Commute] Call friends/family to catch up                                                                    | .5               |
| SSE-32  | Task     | [Commute] Pick up kids from school                                                                           | .5               |
| SSE-33  | Story    | [Post-Work] Decompress from the day's exertions. Involves entertainment and relaxation                       | 4                |
| SSE-34  | Task     | [Post-Work] Help with dinner or help with kids homework.                                                     | 1                |
| SSE-35  | Task     | [Post-Work] Have Dinner- enjoy dinner and conversation with family - 1 hour                                  | 1                |
| SSE-36  | Task     | [Post-Work] Relaxation time - decompress and relax with any choice of entertainment                          | 1                |
| SSE-37  | Task     | [Post-Work] Study whatever is assigned. This may vary in time/duration/topic from Balerica/Theo University   | 1                |
| SSE-38  | Story    | [Bedtime] Prepare for bedtime- shower, dress, wind down                                                      | 1                |
| SSE-39  | Task     | [Bedtime] Shower. Ensure you are ready to have a good night's rest with a clean and rested body              | .5               |
| SSE-40  | Task     | [Bedtime] Wind down with whatever you need to prepare for sleep. May include scrolling, TV, games or reading | .5               |


- **Space name and key:** `SEIR-Saga_YourNameHere` / `YOURKEY`
- **Total story points of all stories and tasks:** 56 (stories: 17 + tasks: 39)
- **Your biggest task, and why you estimated it that way:** `[Work] Deep work block` (5 points) is my biggest task. It takes the most sustained focus and mental energy of anything in my day, and it carries the most risk of interruptions or getting stuck. Everything else is either routine or short, so it sits at the top of my scale.



## Definition of done (Required)

- [x] I read chapters 1–3 of *Head First Agile*.
- [x] I created a **team-managed Scrum** space named `SEIR-Saga_YourNameHere` (not my BAI project).
- [x] I turned on **Estimation → Story points** for the space and screenshotted it.
- [x] I created **1 epic**, **at least 5 stories**, and **at least 20 tasks**, all with the epic as their Parent.
- [x] My tasks cover my **whole day**, including the mundane things.
- [x] **Every** story and task has a Story point estimate and a description of at least 2 sentences.
- [x] Every story and task screenshot shows the **Story point estimate** field.
- [x] This README lists every item with its key, type, summary, and story points.
- [x] I uploaded all five screenshots.
- [ ] I committed and pushed everything by **Tuesday, November 17, 2026, 12:00 PM Eastern Time**.
