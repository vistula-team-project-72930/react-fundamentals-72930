# B07 – React Fundamentals (team presentation)

Recorded technical presentation for **Team Project – IT**, Vistula University.
Track: **basic** (theory with diagrams and code examples, 53 min 31 s; the minimum is 40 min).

This is my copy of our team repository, published under my own GitHub account as the course requires. The slides, the recording and the supporting files are the same for both team members.

## Submission links

| Material | Link |
|---|---|
| GitHub repository (this copy) | https://github.com/vistula-team-project-72930/react-fundamentals-72930 |
| YouTube recording (unlisted) | https://youtu.be/Ij9TFdgxOrg |
| PowerPoint with speaker notes | https://github.com/vistula-team-project-72930/react-fundamentals-72930/blob/main/presentation.pptx |
| PDF version | [presentation.pdf](presentation.pdf) |
| Teammate's repository | https://github.com/vistula-team-project-73701/react-fundamentals-73701 |

## Team

- **72930** – GitHub [@vistula-team-project-72930](https://github.com/vistula-team-project-72930) (this repository)
- **73701** – GitHub [@vistula-team-project-73701](https://github.com/vistula-team-project-73701)

The topic comes from the topic allocation of student 73701 (B07). The allocation rules let a team choose either member's suggested topic, so we prepared one shared presentation on B07.

### What I did (72930)

- **Part 3 – State and hooks** (slides 12–19): `useState`, what happens during a re-render, immutable updates with spread, `filter` and `map`, lifting state up, an overview of the most important hooks and the rules of hooks, and `useEffect` with cleanup and the dependency array.
- **Part 5 – Fetching and rendering tasks** (slides 25–30): fetching tasks inside an effect with a `res.ok` check and an ignore flag, the four UI states (loading, error, empty, success), the custom hook `useTasks`, creating a task with `POST`, and the layered frontend architecture.
- **Summary and references** (slides 33–34).
- Narration of these parts, and a review of the complete slide deck and speaker notes.

### What my teammate did (73701)

- Introduction, why React, how a React app starts, the Vite project, JSX (slides 1–6).
- Components, the component tree, props, lists with keys and conditional rendering (slides 7–11).
- Controlled forms and validation, React Router (slides 20–24).
- Common mistakes, tools and testing, and the closing slide (slides 31–32, 35).

## What the viewer should learn

- How a React single-page application is started and rendered in the browser.
- How to split a user interface into components and pass data down with props.
- How state works, why it has to be updated immutably and when React renders again.
- How to use `useEffect` correctly, and when an effect is not needed at all.
- How to build a controlled form and navigate between pages with React Router.
- How to load data from a REST API and always show loading, error and empty states.

## Chapters

| Start | Part | Slides | Presenter |
|---|---|---|---|
| 00:00 | Introduction: Why React, app start-up, Vite, JSX | 1–6 | 73701 |
| 10:23 | Components and props | 7–11 | 73701 |
| 17:53 | State and hooks | 12–19 | 72930 |
| 30:03 | Forms and routing | 20–24 | 73701 |
| 37:45 | Fetching and rendering tasks | 25–30 | 72930 |
| 46:42 | Common mistakes, tools and testing | 31–32 | 73701 |
| 50:19 | Summary and references | 33–34 | 72930 |
| 52:52 | Closing | 35 | 73701 |

Selected moments:

- 24:53 – overview table of React hooks
- 26:40 – `useEffect` and cleanup (clock example)
- 39:57 – the four states of a data screen
- 41:37 – custom hook `useTasks`
- 43:21 – creating a task and updating the list
- 45:04 – architecture: pages → components → hooks → API module → REST API

## Running example

The whole presentation uses one example: a small **task manager** with a task list, a details page, a form for adding tasks and a checkbox for marking a task as done. The code on the slides targets React 19 with Vite and React Router v8. It assumes a backend that provides `GET /api/tasks` and `POST /api/tasks` in the format of the course's task API. Because this is the basic track, there is no separate runnable application in the repository.

## Files

```text
react-fundamentals-72930/
├── README.md
├── presentation.pptx   # editable slides, every slide has full speaker notes
├── presentation.pdf    # read-only copy of the slides
├── doc/diagrams.md     # the presentation diagrams as Mermaid
└── tools/              # scripts used to generate slides, narration and video
```

The narration uses synthetic voices, which the course rules allow. Its text is exactly the speaker notes in `presentation.pptx`.

## Sources

- React – Learn React: https://react.dev/learn
- React – Hooks API reference: https://react.dev/reference/react
- React – You Might Not Need an Effect: https://react.dev/learn/you-might-not-need-an-effect
- React – Thinking in React: https://react.dev/learn/thinking-in-react
- React Blog (React 19.3): https://react.dev/blog
- React Router v8 documentation: https://reactrouter.com/
- Vite guide: https://vite.dev/guide/
- MDN – Fetch API: https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API
- React Testing Library: https://testing-library.com/docs/react-testing-library/intro/
- Vitest: https://vitest.dev/
- Course topic list (B07): https://github.com/jakubsitekai/vistula-claude-glm/tree/main/grading
