# Interview prep app: requirements

Last updated: 2026-12-28

The app helps BTech students go from “I studied this” to “I can explain this in an interview”. It teaches a topic through a story, shows which companies asked about it, and makes students answer before they see the solution.

**Confirmed** means Samriddhi said it or said yes to it in the project chat. **Suggested** means Claude proposed it and it still needs a yes or no. All priorities and acceptance criteria are suggestions until Samriddhi approves them.

## Problem statement

Students read about a topic, feel they understand it, and then cannot recall or explain it when someone asks. Long videos and plain text also make many of them bored before they finish.

**Evidence so far comes from one person.** In a project evaluation, Samriddhi was asked about React and postorder tree traversal, with a real-world example. After about 2 hours of reading with ChatGPT, they forgot parts, got nervous and could not explain the answer. Interviews with 3 classmates are still to come.

**Why not just use ChatGPT?** It waits for students to ask the right thing. This app shows what companies reportedly asked, with a source, and makes students answer first.

The result that matters most is **confidence in interview questions** (confirmed, 23 Dec). Students need to understand a topic, know how it is asked, and be able to say the answer.

## Target users

- **First users (confirmed):** BTech students, starting with 2nd-year batchmates, preparing for internships and placements.
- **How they study (confirmed):** many are introverts who do not want to share their goals or ideas with a group.
- **Later users (suggested):** students in other years and colleges, once the first group finds it useful.

## User roles

| Role | What they do | Status |
| --- | --- | --- |
| Student | Learns a topic, tries interview questions, revises | Confirmed |
| Content owner (Samriddhi) | Adds and corrects lessons, questions and sources | Suggested |

## V1 scope

**V1 launches in one month with 5 finished topics (confirmed, 28 Dec).** There is one each in DSA, web development, DBMS and SQL, operating systems, and computer networks. This replaces the earlier plan of 16 topics.

**All 8 subjects and their full topic lists are visible from the first day.** Unfinished topics say “Coming soon”. New topics are added every week, most asked first. A pace of 2 or 3 a week is suggested.

The five topics below are suggested. The counts show how many of the prototype’s 44 interview reports mention each one.

| Subject | Suggested launch topic | Reports |
| --- | --- | --- |
| DSA | Linked lists | 16 |
| Web development | React state and rendering | 8 |
| Operating systems | Paging and virtual memory | 5 |
| DBMS and SQL | Indexes | 4 |
| Computer networks | TCP and UDP | 3 |

Linked lists and React state already have content to reuse. Programming and OOP, system design, and explaining your own projects open later, as Samriddhi learns them. The prototype’s list of 76 topics is the starting point for the full list (suggested).

Topics about your own projects are interview practice only, so FR-02 to FR-04 do not apply to them (suggested).

**V1 has a small backend and database (confirmed, 27 Dec).** They serve topics and interview questions. Without sign-in, they store nothing about students. V1 is a new app that can reuse the prototype’s content (approved with the architecture).

## Functional requirements

The core of V1 is one path per topic: learn it, see how it was asked, type or say the answer, get a rating, then see the full answer. The date shows when a confirmed item was said or agreed in the chat.

### Learn a topic

| ID | Requirement | Priority | Status | Said on |
| --- | --- | --- | --- | --- |
| FR-01 | Students browse topics by subject, marked basic, medium or hard. The full app covers eight subjects: programming language with OOP, DSA, DBMS and SQL, web development, operating systems, computer networks, system design basics, and explaining your own projects. | Must | Confirmed | 26 Dec |
| FR-02 | Each lesson has a real-world example, the syntax, where to use it and why, in the style of the chai lesson. | Must | Confirmed | 22 and 27 Dec |
| FR-03 | Each lesson has a picture, diagram or animation that the student can interact with. | Must | Confirmed | 22 and 23 Dec |
| FR-04 | Each coding lesson has up to 3 debug challenges, each told as an interesting story. | Should | Confirmed | 23 Dec |
| FR-05 | Each topic has a one-page revision note. | Should | Confirmed | 23 and 27 Dec |
| FR-25 | Every topic is listed from the first day. Unfinished topics are marked “Coming soon” and cannot be opened. | Must | Confirmed | 28 Dec |

### Prepare for the interview

| ID | Requirement | Priority | Status | Said on |
| --- | --- | --- | --- | --- |
| FR-06 | Each topic shows whether it has been asked in interviews and, if so, the question and the company name. | Must | Confirmed | 27 and 28 Dec |
| FR-07 | Each question shows how to explain the answer to an interviewer. | Must | Confirmed | 27 Dec |
| FR-08 | The app teaches how to frame an explanation, not only what the finished answer is. | Must | Confirmed | 27 Dec |
| FR-09 | The student answers first, by typing or by saying it aloud, and can ask for hints. The full answer stays hidden until then. | Must | Confirmed | 27 and 28 Dec |
| FR-10 | After answering, the student gets a rating and sees which key points they missed. Then the full answer opens. | Must | Confirmed | 27 and 28 Dec |
| FR-26 | The rating comes from the key points the student ticks, such as 3 out of 5, because V1 has no live AI. | Must | Suggested |  |
| FR-11 | Each question shows a likely follow-up question. | Should | Confirmed | 27 Dec |
| FR-12 | A topic with no reported question clearly says so. | Must | Confirmed | 28 Dec |
| FR-29 | A topic with no reported question offers a practice question without a company name. | Should | Suggested |  |
| FR-27 | A 60-second timer helps students say their answer aloud. | Should | Suggested |  |
| FR-28 | A “Try again” list brings missed questions back a few days later. | Should | Suggested |  |

### Practise DSA

| ID | Requirement | Priority | Status | Said on |
| --- | --- | --- | --- | --- |
| FR-13 | Each DSA question has its answer in the app. | Must | Confirmed | 27 Dec |
| FR-14 | Each DSA question links to its LeetCode problem when one exists. | Must | Confirmed | 27 Dec |
| FR-15 | Help comes in steps: hints, the simple solution, then the faster one with its time complexity. | Should | Confirmed | 27 Dec |

### Personal and supporting features

| ID | Requirement | Priority | Status | Said on |
| --- | --- | --- | --- | --- |
| FR-16 | Lessons can vary from person to person. What should vary is still open (question 3). | Could | Confirmed | 22 Dec |
| FR-17 | Samriddhi can add or correct a topic, question or source without changing the app’s code. | Must | Suggested |  |
| FR-18 | The app remembers, in the student’s own browser, which topics and questions they have finished. | Should | Confirmed | 27 Dec |
| FR-19 | Topics can be sorted by how often they appear in the collected interview reports. | Could | Suggested |  |
| FR-20 | Students can filter questions by company or company group. | Could | Suggested |  |
| FR-21 | AI gives feedback on an answer written in the student’s own words. | Won't in V1 | Confirmed | 27 Dec |
| FR-22 | Students can report a mistake in a lesson or answer. | Could | Suggested |  |
| FR-23 | Lessons are available in Hinglish or Hindi as well as English. | Won't in V1 | Suggested |  |
| FR-24 | Students can sign in and keep their progress on several devices. | Won't in V1 | Confirmed | 27 Dec |

## Non-functional requirements

Accuracy comes first, because a wrong answer learned here could cost a student an interview. The numbers below are suggested targets.

| ID | Requirement | Priority | Status |
| --- | --- | --- | --- |
| NFR-01 | **Engaging:** students see and do things instead of reading long text or watching long videos. | Must | Confirmed |
| NFR-02 | **Encouraging:** wrong answers get help, never scolding. | Must | Confirmed |
| NFR-03 | **Accurate:** Samriddhi reviews every lesson and answer, and all sample code is run before it is published. | Must | Suggested |
| NFR-04 | **Understandable code:** Samriddhi can explain every part of the code. | Must | Confirmed |
| NFR-05 | **Low cost:** hosting costs ₹0 a month. | Must | Confirmed |
| NFR-06 | **Phone and laptop:** every screen works from 360 px wide upwards. | Must | Suggested |
| NFR-07 | **Short:** one lesson takes about 15 minutes or less. | Should | Suggested |
| NFR-08 | **Fast:** a topic opens within 3 seconds on a normal 4G connection. | Should | Suggested |
| NFR-09 | **Accessible:** everything works with a keyboard, and text has readable contrast. | Should | Suggested |

## Business rules

| ID | Rule | Status |
| --- | --- | --- |
| BR-01 | Interview data comes from YouTube creators with a good following who share their own interviews, and from official company websites. | Confirmed |
| BR-02 | The app has no group features, so students never have to share their goals or ideas with others. | Confirmed |
| BR-03 | The full answer stays hidden until the student has tried. | Confirmed |
| BR-04 | Using every hint also counts as trying, so nobody gets stuck. | Suggested |
| BR-05 | A company’s name appears on a question only when a linked source reports it. | Suggested |
| BR-06 | Advice from an official company page is labelled as advice, not as a question that was asked. | Suggested |
| BR-07 | The app says that its answers are its own, not the company’s. | Suggested |
| BR-08 | A LeetCode link that is only similar to the question is labelled “Close match”. | Suggested |
| BR-09 | Questions are written in the app’s own words. LeetCode problem text is linked, not copied. | Suggested |
| BR-10 | “Most asked” is described as a guide based on the collected reports, not a prediction. | Suggested |
| BR-11 | A topic opens to students only after Samriddhi has checked it. | Suggested |
| BR-12 | Before publishing a topic, Samriddhi explains it aloud without notes. | Suggested |

## Acceptance criteria

A requirement is done when its check below passes for every topic published in V1. These checks are all suggested.

| ID | Done when |
| --- | --- |
| FR-01 | All 8 subjects and their topic lists are visible. Every open topic shows basic, medium or hard. |
| FR-02 | The lesson has a real-world example, where to use it, why, and the syntax if the topic has any. |
| FR-03 | Tapping or changing something in the picture visibly changes it, and the change shows the idea being taught. |
| FR-04 | Each challenge starts with broken code. The check rejects the broken code, accepts a correct fix, and offers a hint. |
| FR-05 | The note prints on one A4 page and covers the idea, syntax, common mistakes and key interview points. |
| FR-06 | Every named question shows the company and a source link that opens. |
| FR-07 | Each explanation has an opening line, the points in order, an example and a mistake to avoid. |
| FR-08 | A framing guide is available for coding questions and for theory questions, and each question’s explanation follows it. |
| FR-09 | When a question opens, the answer is not visible. The student can type an answer or mark that they said it aloud, and can open hints. |
| FR-10 | The rating and the missed key points appear before the full answer. A typed answer is shown beside the key points. |
| FR-11 | At least one follow-up question, with a short answer, appears after the main answer. |
| FR-12 | A topic with no report shows “No reported question yet”. |
| FR-13 | The code answer runs and passes its test cases, including empty and single-item inputs where they apply. |
| FR-14 | The link opens the right LeetCode problem. If no matching problem exists, no link is shown. |
| FR-15 | Hints open one at a time. The simple and faster solutions each show time and space complexity. |
| FR-17 | Samriddhi can add a new question with its company, source and answer by editing content only, and it appears in the app. |
| FR-18 | After closing and reopening the app in the same browser, finished topics and questions are still marked. |
| FR-25 | An unfinished topic shows “Coming soon”. Neither its button nor its direct link opens a lesson. |
| FR-26 | Ticking 3 of 5 key points shows “3 out of 5”, and the 2 unticked points are listed as missed. |
| FR-27 | The timer counts down 60 seconds, can be stopped or skipped, and records no sound. |
| FR-28 | A question with missed points returns after 3 days, and leaves the list once every point is ticked. |
| FR-29 | The practice question is clearly labelled as practice and shows no company name. |

## Assumptions

None of these is proven yet. The first is the riskiest.

- Students will come back on their own because they want an internship. Suggested test: 5 classmates use the app for a week without reminders, and at least 3 return.
- The chai lesson style works for other subjects. Early feedback on the chai lesson was positive, but that is one lesson on one topic.
- Trying an answer first builds more confidence than reading a finished one.
- Enough interview questions with a real source can be found for each V1 topic.
- Students are comfortable reading lessons in English.
- Students are honest when they tick the key points they covered.
- Checking one topic takes about 3 hours. This is a guess, so time the first topic.

## Constraints

The first four come from the technology prompt Samriddhi shared on 27 Dec and are treated as confirmed.

- One developer, Samriddhi.
- One month for the first version, with development continuing afterwards.
- A hosting budget of ₹0 a month.
- Samriddhi must understand and be able to explain the code.
- At least 3 hours a day of Samriddhi’s time, or about 90 hours in the month (confirmed, 28 Dec).

## Out of scope for V1

Items marked confirmed are decided. The rest are suggestions to keep V1 within a month.

- Squads, chat, leaderboards and any other group feature (confirmed, 22 Dec).
- Lessons on any topic a student types in. The focus moved to interview subjects on 26 Dec.
- Running or judging DSA code inside the app. LeetCode does this.
- Full project building, mock interviews with a person, and job listings.
- Payments, a separate mobile app, and Hinglish or Hindi lessons (FR-23).
- Sign-in (FR-24) and live AI, including AI feedback (FR-21) (both confirmed, 27 Dec).
- Recording or judging what students say aloud.

## Open questions

None of these blocks the project setup. Most have a suggested answer.

1. **Are these the right 5 launch topics?** Suggested: Linked lists, React state and rendering, Indexes, Paging and virtual memory, and TCP and UDP.
2. **Can written interview reports be used as sources?** BR-01 names YouTube and official websites, but most prototype questions come from written reports on GeeksforGeeks and LeetCode. Suggested: yes, with a link to each report. Also decide what counts as “a good following” on YouTube.
3. **What should vary from person to person?** It could be the level, the real-world example, the language, or the topic. Suggested: only the topic and level in V1.
4. **When does the one month start?** Only Samriddhi can answer this.
5. **Which programming language are DSA answers written in?** Java, C++ and Python were discussed, and none was chosen. Suggested: the one Samriddhi knows best, because every answer has to be checked.
6. **Do classmates have the same problem?** Samriddhi will ask 3 of them when they last got stuck explaining something, and how they had prepared. Their answers may change the problem statement.
