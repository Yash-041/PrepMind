# Screenshots

Screenshots of the running PrepMind AI app, for use in the root `README.md`.
Only add real captures of the application. Don't add mock-ups or placeholder images.

## Folders

Each folder covers one part of the app. The routes are the pages to capture.

| Folder | What goes here | Pages to capture |
|---|---|---|
| `01-overview/` | The app as a whole: a chat answer with the sidebar, citations and rendered maths | `/?chat=<id>` |
| `02-authentication/` | Sign-up, login, email verification and password reset | `/signup`, `/login`, `/check-email`, `/verify-email`, `/forgot-password`, `/reset-password` |
| `03-ai-chat/` | AI tutor: a streamed answer with LaTeX or chemistry, citation badges, the "textbook sources" panel, off-topic handling | `/?chat=<id>` |
| `04-exam-simulator/` | Mock test: question palette and timer, numerical answers, results and the solution review | `/exam`, `/exam?attempt=<id>` |
| `05-daily-practice/` | Daily 20: a question, the streak calendar, the result with solutions | `/daily` |
| `06-performance-analytics/` | Progress report: stats, subject accuracy, weak and strong chapters, recent activity | `/progress` |

`yash-041-prepmind-diagram.png` in this folder is a file-level component map of the repository. The root README shows it in a collapsible section.

## File names

Use lowercase words separated by hyphens, starting with a two-digit number that sets the display order within the folder:

```
NN-short-description.png
```

Examples:

```
02-authentication/01-login-page.png
02-authentication/02-signup-form.png
03-ai-chat/01-streamed-answer-with-citations.png
03-ai-chat/02-off-topic-redirect.png
04-exam-simulator/01-result-summary.png
04-exam-simulator/02-numerical-question.png
04-exam-simulator/03-mcq-question-palette.png
```

- Format: `.png` for screens. Use `.gif` or `.webp` only for short animations (for example, an answer streaming in).
- Mark variants at the end of the name: `-dark` or `-mobile` (for example, `01-login-page-dark.png`).
- No spaces, capitals or dates in file names.
- Keep each file under about 1 MB so the README loads quickly (crop to the app window and compress if needed).

## Before you commit a screenshot

Check that it doesn't show private data: real email addresses, other students' names, API keys, `.env` contents or browser bookmarks. Use a test account.

Captures of textbook pages (such as `03-ai-chat/01-citations-verification.png` and `02-citations-verification.png`) are there only to show a citation being checked against its source. Keep them to the cited page, and label them as NCERT material wherever they are shown.

## Showing screenshots in the root README

Paths are relative to the repository root:

```markdown
![AI tutor answer with textbook citations](docs/screenshots/03-ai-chat/01-streamed-answer-with-citations.png)
```

To set a width or place two screenshots side by side, use HTML:

```html
<p>
  <img src="docs/screenshots/04-exam-simulator/03-mcq-question-palette.png" alt="Exam question palette and timer" width="49%">
  <img src="docs/screenshots/04-exam-simulator/01-result-summary.png" alt="Exam result summary" width="49%">
</p>
```

Each folder contains an empty `.gitkeep` file. Git doesn't track empty folders, so this keeps the structure in the repository. Leave it there, or delete it once the folder has screenshots.
