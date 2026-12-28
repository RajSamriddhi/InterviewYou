# Architecture

Approved by Samriddhi on 2026-12-27. Topic status, ratings and the "Try again" list were added on 2026-12-28 to match the new launch plan. Rating by ticked key points and the "Try again" list are still suggestions. This describes the planned V1. [PROGRESS.md](PROGRESS.md) says what is built. Folders that are still empty hold a short README saying what belongs there.

V1 is one React website, one small Express API and one Postgres database, kept in one GitHub project.

## How the parts fit together

```mermaid
flowchart LR
  subgraph Browser["Student's browser"]
    React["React app<br/>lessons, hints, answer, rating"]
    Storage["Local storage<br/>progress, ratings, try again"]
  end
  subgraph Vercel
    Site["Website files<br/>built React app with lessons"]
    API["Express API<br/>read only"]
  end
  subgraph Neon
    DB[("Postgres")]
  end
  subgraph Repo["Project on GitHub"]
    Content["Content files"]
    Script["Loading script"]
  end
  Site -- page --> React
  React <--> Storage
  React <-- JSON --> API
  API <-- SQL --> DB
  Content --> Script
  Script -- load --> DB
  Repo -- deploy --> Vercel
```

| Part | Responsible for | Not responsible for |
| --- | --- | --- |
| React app | Showing topics, lessons, hints and answers; hiding an answer until the student tries | Knowing which company asked what |
| Local storage | Remembering finished topics and questions, the latest rating, and which questions to try again | Anything needed on a second device |
| Express API | Returning topics and questions from the database | Lessons, progress or changing content |
| Postgres | Linking questions to companies and sources | Lesson text and pictures |
| Content files | The original copy of every topic, question and source | App behaviour |
| Loading script | Checking the files, then filling the database | Running while students use the app |

## Request lifecycle

Example: a student opens Linked lists.

1. The browser loads the React app. The lesson is already inside it.
2. React requests `GET /api/topics/linked-lists/questions`.
3. Express checks that the topic name has a valid form and calls one query function.
4. The query joins questions, reports, companies and sources.
5. Express returns JSON. An unknown topic gets a 404. An unexpected error gets a 500 with a plain message.
6. React shows each question with its company and source, and keeps the answer closed.
7. The student types an answer or says it aloud, or uses every hint. They tick the key points they covered, and React shows a rating and what they missed.
8. The full answer opens. Local storage keeps the rating and the "Try again" date. Nothing is recorded or sent to the server.

The answer reaches the browser in step 5, before it is shown. This is acceptable because the app is for practice, not exams.

## API routes

| Route | Returns | Supports |
| --- | --- | --- |
| `GET /api/health` | Whether the server is running | Setup and checks |
| `GET /api/topics` | Every topic with its status and number of reports | FR-06, FR-12, FR-19, FR-25 |
| `GET /api/topics/:slug/questions` | All questions for one topic, with companies, sources and answers | FR-06 to FR-15 |

## Database

```mermaid
erDiagram
  SUBJECTS ||--o{ TOPICS : has
  TOPICS ||--o{ QUESTIONS : has
  QUESTIONS ||--o{ REPORTS : "asked in"
  COMPANIES ||--o{ REPORTS : "named in"
  SOURCES ||--o{ REPORTS : supports
```

| Table | Main information |
| --- | --- |
| subjects | name, order |
| topics | subject, name, short name for the link, level, order, status |
| questions | topic, type, question text, opening line, example, mistake to avoid, LeetCode link and match type, details (JSON) |
| companies | name |
| sources | type, title, link, publisher, date |
| reports | question, company, source, role, when it was asked |

- Every report must have a source, so a company name cannot be stored without one (BR-05).
- A question with no report is a practice question (FR-12). This is not stored separately.
- The `details` column holds hints, key points, solutions and follow-ups, because they are always read together.
- Each topic has a status: open or coming soon (FR-25). A topic opens when its content is finished.
- There is no student table.

## Module boundaries

| Folder | Holds | Rule |
| --- | --- | --- |
| `client/src/pages` | One screen each: home, topic, question | No direct API calls |
| `client/src/components` | Reusable parts, such as hints and the hidden answer | Does not know which topic it is in |
| `client/src/lessons` | One folder per topic: text and interactive picture | One lesson never imports from another |
| `client/src/lib` | `api.js` for requests, `progress.js` for local storage | The only client code that touches the network or storage |
| `server/src/routes` | Checks the request and sends the response | Contains no SQL |
| `server/src/queries` | One function per SQL query | The only server code that contains SQL |
| `content` | Topic list, questions, companies and sources | Data only, no code |
| `scripts` | The loading script | The only code that writes to the database |

The website and the loading script read the same topic list in `content`, so topics and lessons work even if the API is down.

## When something fails

| What fails | What the student sees | How it is handled |
| --- | --- | --- |
| The database is waking up | The lesson at once, questions a little later | Show "Loading questions", then try once more |
| The API or database is down | The lesson works; questions show a short message | A "Try again" button, never a blank page |
| A monthly free limit is used up | The API message above, or no app if Vercel pauses it | Check usage every week |
| Local storage is cleared or blocked | Progress starts from zero | The app still works |
| A source or LeetCode link stops working | A link that does not open | Check all links before each release |
| A content file has a mistake | Nothing | The loading script stops, names the file and changes nothing |

## Risks

1. **Wrong answers.** The design cannot catch these alone. Samriddhi reviews each answer, and tests run the code solutions.
2. **Website and API on one host.** Deploy the health check before writing features.
3. **Website and database showing different content.** Make the loading script part of every release.
4. **Interactive lessons taking too long.** Reuse two or three picture types, starting with the 5 launch topics.

## Left out on purpose

An admin page, a state library, an ORM, a caching layer, separate services and Docker are not in V1. Reasons are in [DECISIONS.md](DECISIONS.md).
