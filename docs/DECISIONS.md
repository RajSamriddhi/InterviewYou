# Decisions

Only decisions Samriddhi made or approved. Add new ones at the end. If a decision changes, add a new entry and mark the old one "Replaced by D-xx".

| ID | Date | Decision | Why | What it costs us |
| --- | --- | --- | --- | --- |
| D-01 | 2026-12-22 | No group features | Many students are introverts and do not want to share goals | Friends cannot motivate each other inside the app |
| D-02 | 2026-12-23 | Interview confidence is the main result | It matters most for getting an internship | Other ideas, such as full projects, wait |
| D-03 | 2026-12-26 | Cover the eight subjects interviews test | Students need more than web development | More content to write and check |
| D-04 | 2026-12-27 | Students try before seeing the answer | In an interview they must say it themselves | One extra step before the answer |
| D-05 | 2026-12-27 | Interview data comes from well-followed YouTube creators and official company sites | Students can trust it | Finding exact questions takes time |
| D-06 | 2026-12-27 | V1 covers all eight subjects with a few topics each. **Replaced by D-14** | It shows the full idea sooner | Less depth in each subject |
| D-07 | 2026-12-27 | Hosting costs ₹0 a month | Limited budget | Free plans have limits and can sleep |
| D-08 | 2026-12-27 | No sign-in and no live AI in V1 | Saves money and time | Progress stays in one browser, and students check their own answers |
| D-09 | 2026-12-27 | V1 has a small backend and database | Full-stack practice to show in interviews | More to build than files alone would need |
| D-10 | 2026-12-27 | JavaScript with Express for the backend | One language to learn and explain | No Java or Python practice in the app's own code |
| D-11 | 2026-12-27 | React with Vite, Postgres on Neon, Vercel hosting | Simplest choices that fit ₹0 and one month | Vercel's free plan is non-commercial only |
| D-12 | 2026-12-27 | The architecture in `ARCHITECTURE.md`, as a new app | Small parts with clear jobs | The prototype's code is not carried over, though its content can be |
| D-13 | 2026-12-27 | Code lives in a private GitHub repository | Backed up with full history, and Vercel can deploy from it | Classmates cannot see the code unless it is made public |
| D-14 | 2026-12-28 | V1 launches in one month with 5 finished topics, one each in DSA, web development, DBMS and SQL, operating systems, and computer networks. All 8 subjects and full topic lists are visible, and new topics are added every week | It fits about 90 hours, and Samriddhi already knows these five subjects | Most topics say "Coming soon" at launch |
| D-15 | 2026-12-28 | Students type or say their answer, can ask for hints, and get a rating before the exact answer | Reading alone did not help Samriddhi recall or explain a topic | More to build for each question |
| D-16 | 2026-12-27 | Samriddhi builds the project by hand from a guide and pushes it to GitHub without giving Claude access | To learn what each file does and how the parts connect | Setup takes longer |

## What D-12 leaves out, and when to reconsider

| Left out | Why | Reconsider when |
| --- | --- | --- |
| Admin page | Needs sign-in | Someone else adds content |
| State library | Few values are shared between screens | Passing data between components becomes painful |
| ORM | Three routes need only a few queries | There are many more tables |
| Caching layer | Traffic is small | The 3-second target is missed |
| Separate services, queues, Docker | One developer and one small API | Probably never for this app |

## Not decided yet

Open questions are kept in [REQUIREMENTS.md](REQUIREMENTS.md#open-questions).
