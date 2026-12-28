# Best practices

Suggested working rules for a small project with one developer. Samriddhi can change any of them.

## Code

- Give each function one job and a name that says what it does.
- Use `camelCase` for variables and functions, `PascalCase` for React components, and `snake_case` for database names.
- Name a component file after its component, such as `HintList.jsx`.
- Add a comment to explain why something is done, not what the line does.
- Copy code once if needed. Turn it into a shared function when it is needed a third time.
- Remove unused code instead of commenting it out.

## React

- Keep state in the closest component that needs it.
- Every screen that loads data handles loading, error and empty results.
- Use real buttons, links and headings, so keyboards and screen readers work.
- Start with the phone layout, then widen it.

## Express and SQL

- Pass values to SQL as parameters. Never join user input into a query.
- Send errors as `{ "error": "plain message" }`. Never send internal details to the browser.
- Keep secrets in environment variables. Commit only `.env.example`, without real values.

## Content

- Write in simple words a 2nd-year student understands.
- Open every source before adding it. Follow the business rules in [REQUIREMENTS.md](REQUIREMENTS.md).
- Write questions in the app's own words. Link to LeetCode instead of copying its text.
- Run every code answer before publishing it.
- Compare each technical claim with a trusted reference.
- Explain the topic aloud without notes before publishing it (BR-12).
- Change a topic's status to open only after these checks.

## Tests

Test what would hurt a student or be hard to notice:

1. DSA code answers give correct results, including for empty and single-item inputs.
2. The loading script rejects a report without a source.
3. The answer stays hidden until an attempt or every hint, and the rating matches the ticked points.
4. Each API route handles a normal request and an unknown topic.
5. Progress is still there after a reload.
6. A "Coming soon" topic cannot be opened, even from its direct link.

## Git

- Use one branch and one small change per requirement.
- Start commit messages with the requirement ID when there is one, such as `FR-09: hide answer until attempt`.
- Before merging, run the tests and code checks, and explain the change aloud in your own words.
