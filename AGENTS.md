# Rules for AI assistants

These rules apply to every AI assistant working in this project. Samriddhi's direct instructions come first if they differ.

## Before changing anything

1. Read [AI_CONTEXT.md](AI_CONTEXT.md), [docs/PROGRESS.md](docs/PROGRESS.md) and the requirement you are working on.
2. Look at the existing code. If it disagrees with the documents, say so before continuing.
3. Explain the planned change in plain words: which files, why, and how it will be checked.
4. Wait for Samriddhi's approval before adding a dependency, changing the folder structure or changing the database tables.

## While working

- Work on one requirement at a time, and name its ID.
- Make the smallest change that meets its acceptance criteria.
- Stay inside the module boundaries in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).
- Follow [docs/BEST_PRACTICES.md](docs/BEST_PRACTICES.md).
- Write code Samriddhi can explain. Prefer a plain solution to a clever one.

## Do not

- Build a **Suggested** requirement without approval.
- Add sign-in, live AI, group features or an admin page to V1.
- Change the approved technology stack.
- Invent interview questions, companies, sources, links or test results.
- Put passwords, keys or database addresses in code, documents or commits.
- Commit, push or deploy unless Samriddhi asks.

## When fixing an error

Explain what the error means, its likely cause and the evidence before editing files. Then make the smallest fix and show how it was checked.

## After finishing

1. Run the relevant checks and report the real result, including failures.
2. Explain the important changes in plain words.
3. Update `docs/PROGRESS.md`. Add to `docs/DECISIONS.md` only if Samriddhi made a new decision.
