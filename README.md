# AssignPro

Educational platform for courses, classes, coding tests, question banks, submissions, and grading — with a desktop app for a full local coding workspace.

## What’s included

| Part | Purpose |
| --- | --- |
| **Web app** | Teachers and students manage courses, tests, questions, and grading in the browser |
| **API** | Auth, courses/classes, tests, submissions, notifications, and AI assistant |
| **Desktop app** | Electron workspace: code editor, terminal, local run, exam mode |

Desktop installers (Windows, macOS, Linux) are published on [GitHub Releases](../../releases).

---

## Roles & access

AssignPro uses a **Course → Class** hierarchy:

| Role | Access |
| --- | --- |
| **Platform admin** | Full system access |
| **Course admin** | Everything inside a course |
| **Class teacher** | Their class(es) within a course |
| **Student** | Assigned classes and published tests |

- Register / sign in (email or username)
- Password reset
- Role-based pages and dashboards
- Active course switching for staff

---

## Courses & classes

- Create and manage courses
- Course dashboard for staff
- Classes with name, description, teacher, students, and join code
- Join by link (optional join password)
- Add / remove students; users can belong to multiple classes
- Per-class AI agent policy settings (what assistants can do)

---

## Tests

- Create, edit, publish, or keep as draft
- Time limit and scheduled start / end
- Assign to classes; total points from questions
- Public test links
- Students start, continue, auto-save answers, and submit once

---

## Question bank

| Type | Notes |
| --- | --- |
| **Single choice** | Options + one correct answer |
| **Multiple choice** | Options + one or more correct answers |
| **Coding** | Language + test cases (auto-graded when run) |
| **Project** | File / project tree submissions |

- Categories for organization (per course)
- Point values and search / filter
- Import from CSV / Excel (choice and coding questions)
- Coding languages: JavaScript, Python, C, C++, Java, Go, Lua, Rust

---

## Submissions & grading

- Auto-grade single / multiple choice
- Auto-grade coding answers against test cases
- Manual grade / re-grade with comments and feedback
- Review submitted code and project files in the editor
- Submission lists per test for teachers and admins

---

## AI assistant

- Chat UI with quick actions and free-text
- Server-side processes with class and role checks
- Teachers/admins enable processes per class
- Spec-driven grading workflow (draft specs and review; scoring stays deterministic)

---

## Notifications & admin

- In-app notifications; staff can send messages
- Admin user management (roles, status, class assignments)
- Dashboard stats and activity overview
- System logs for admins

---

## Desktop & code editor

Available in the Electron app:

- Full workspace: create, edit, rename, delete files and folders
- Monaco editor with IntelliSense (JavaScript / Python) and semantic highlighting
- Persistent terminal sessions
- Run code locally; install packages (npm / pip)
- Debugger support
- Exam / lockdown mode and browser policy during tests
- Open submitted projects for teacher review

---

## Languages & UX

- English and Hebrew (i18n)
- Role-aware navigation and dashboards

---

## Releases

Download the latest desktop builds from the [Releases](../../releases) page:

- **Windows** — installer (`.exe`)
- **macOS** — `.dmg` (Apple Silicon / Intel as published)
- **Linux** — `.deb` and `.AppImage`

The web app is used from the browser; the desktop app adds the local editor, terminal, and exam features above.
