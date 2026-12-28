# Technology stack

Approved by Samriddhi on 2026-12-27. The full comparison of alternatives is in the [technology options document](https://claude.ai/artifact/YP435SEzDTVDoFWbfevJaL). React, Vite, Express, Vitest, ESLint and Prettier are installed. React Router and `pg` will be added when first used.

## Main choices

| Layer | Choice | Why | Reconsider if |
| --- | --- | --- | --- |
| Language | JavaScript | One language for the whole app | V1 is finished; TypeScript is the next step |
| Frontend | React with Vite | Many small interactive parts, and a clear split from the backend | Students must find topics through Google search |
| Backend | Express | Small, and every step of a request is visible | Backend jobs in Java or Python become the goal |
| Database | Postgres on Neon | The data is linked, and it stays standard Postgres | Sign-in is added; Supabase includes it |
| Hosting | Vercel Hobby | Runs the website and Express in one place for ₹0 | The app earns money, or free limits are reached |

## Smaller choices

| Need | Choice |
| --- | --- |
| Database access | Plain SQL with the `pg` library |
| Styling | Plain CSS, one file per component |
| Page links | React Router |
| Tests | Vitest |
| Code checks | ESLint and Prettier |
| Student progress | Browser local storage |

## Versions

Current versions on 2026-12-27, from the npm registry. `package-lock.json` records the exact installed versions.

| Tool | Version | Node.js needed |
| --- | --- | --- |
| Node.js | 24 (long-term support) | |
| React | 19.3.1 | Set by Vite |
| Vite | 8.4.6 | 20.19 or later, or 22.12 or later |
| React Router | 8.5.5 | 22.22 or later |
| Express | 5.3.0 | 18 or later |
| Vitest | 5.1.2 | 22.12 or later, 24, or 26 and later |
| ESLint | 10.17.0 | 20.19 or later, 22.13 or later, or 24 and later |

Use Node.js 24.15 or later, because the test browser (jsdom) needs it. Vercel [supports 24.x](https://vercel.com/docs/functions/runtimes/node-js/node-js-versions), and `package.json` asks for it.

## Free plan limits

Checked on 2026-12-27.

| Service | Limits that matter |
| --- | --- |
| [Vercel Hobby](https://vercel.com/docs/plans/hobby) | 100 GB transfer and 1 million function calls a month. [Personal or non-commercial use only](https://vercel.com/legal/terms). |
| [Neon Free](https://neon.com/docs/introduction/plans) | 1 GB storage and 100 compute hours a month per project. Sleeps after 5 minutes without use. |
| [Browser local storage](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria) | Up to 5 MiB. With tracking protection on, Safari deletes it after 7 days of browser use without a visit. |

**Unresolved:** Samriddhi has not said whether the app will stay non-commercial.
