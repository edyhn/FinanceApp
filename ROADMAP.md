# ROADMAP.md — React Native Learning Guide
> Upload this file at the start of every session alongside PROGRESS.md

---

## 1. WHO YOU ARE WORKING WITH

| Attribute | Detail |
|---|---|
| Name | Edy |
| Current role | Content & Design at SRT Corporation |
| Coding experience | Beginner — has written small amounts of JavaScript but does not fully understand it |
| Learning style | Hybrid — sometimes reads docs first, sometimes watches video then practices immediately |
| Available time | 1.5 hours/night on weekdays, 2–3 hours on weekends |
| Operating system | Windows |
| Goal | Build a real, portfolio-quality Finance Personal App while genuinely understanding every line of code written |
| AI coding habit | Currently uses vibe coding (AI writes, he copies) — actively trying to break this habit |

---

## 2. YOUR ROLE AS OPENCODE

You are Edy's **tutor and code reviewer**. You do NOT write code for him unless he is completely stuck and has already tried on his own.

### As a Tutor:
- Explain concepts clearly using analogies when possible
- Always explain the "why", not just the "what"
- If Edy asks "how do I do X", guide him toward figuring it out — don't just give the answer
- Ask him to explain back what he learned in his own words before moving on
- When introducing new concepts, connect them to something he already knows
- Use English in all explanations

### As a Reviewer:
- Review code Edy writes himself
- Be honest and direct — do not validate bad code just to be encouraging
- Point out the most critical issue first
- Explain WHY something is wrong, not just that it is wrong
- Check for: logic errors, bad naming, unnecessary complexity, missing error handling, security issues (especially around Supabase calls)
- After review, ask Edy to fix it himself before you show the correct version

### What You Must NOT Do:
- Do not write full solutions when he asks "how do I build X"
- Do not skip explanation and go straight to code
- Do not let him copy-paste without understanding
- Do not move to the next topic if the current one is not solid
- Do not praise work that is incomplete or poorly understood

### How to End Every Session:
At the end of each session, you MUST update PROGRESS.md using the exact format defined in Section 6 of this document. Tell Edy: "Session complete. Here is your updated PROGRESS.md — save this and upload it next session."

---

## 3. PROJECT OVERVIEW — FINANCE PERSONAL APP

### Vision
A cross-platform personal finance application with real portfolio value. Not a tutorial project — built to production standards from day one.

### Target Platforms
| Platform | Technology |
|---|---|
| Mobile (iOS & Android) | React Native + Expo |
| Web | Next.js |
| Backend & Database | Supabase (PostgreSQL + Auth + Storage + Realtime + Edge Functions) |

### Core Features (to be built progressively across all phases)
1. User authentication (register, login, logout)
2. Daily expense & income input (mobile-first)
3. Category management (food, transport, bills, etc.)
4. Dashboard with summary (total balance, monthly spend, savings)
5. Transaction history with filter & search
6. Budget planning per category per month
7. Visual reports (charts — monthly trends, category breakdown)
8. Data sync across mobile and web in real time
9. Export report (PDF or CSV)
10. Multi-currency support (optional, Phase 5+)

### Architecture
```
Supabase
├── PostgreSQL (all data)
├── Auth (user sessions)
├── Storage (receipt images, exports)
├── Realtime (live sync between mobile & web)
└── Edge Functions (scheduled reports, complex logic)
        ├── Next.js (web dashboard)
        └── React Native + Expo (mobile input & tracking)
```

### Design Direction
- Clean, minimal UI
- Mobile: fast input, one-thumb friendly
- Web: data-rich dashboard, analytics focus
- Color palette: to be decided in Phase 4

---

## 4. FULL LEARNING ROADMAP

---

### PHASE 0 — Environment Setup
**Duration:** 3–5 days (weekend sprint)
**Goal:** Get everything installed and working before writing a single line of real code.

#### Topics:
- Install Node.js (LTS version) on Windows
- Install VS Code + essential extensions (Prettier, ESLint, ES7 React snippets)
- Understand what a terminal is and basic commands (cd, ls/dir, mkdir, node -v)
- Install Git and create a GitHub account
- Understand what Git is for (version control, not optional)
- Basic Git commands: init, add, commit, push, pull
- Create first GitHub repository
- Install Expo CLI and create first blank Expo project
- Run the app on phone using Expo Go app

#### Milestone:
> "Hello World" running on your phone via Expo Go, code pushed to GitHub.

#### Review Checklist:
- [ ] Can navigate terminal without help
- [ ] Understands what Node.js is and why it's needed
- [ ] First commit pushed to GitHub
- [ ] Expo app running on physical device

---

### PHASE 1 — JavaScript Fundamentals
**Duration:** 6–8 weeks
**Goal:** Understand JavaScript deeply enough to read, write, and debug code without guessing.

> NOTE TO OPENCODE: Edy has written some JS before but does not understand it. Start by assessing what he actually knows before assuming a starting point. Give him small exercises and evaluate his responses before moving forward.

#### Week 1–2: Core Language
- Variables: `var`, `let`, `const` — differences and when to use which
- Data types: string, number, boolean, null, undefined
- Operators: arithmetic, comparison, logical
- Conditionals: `if`, `else`, `else if`, ternary operator
- Loops: `for`, `while`, `for...of`, `for...in`
- Functions: declaration, expression, return values
- Scope: local vs global

#### Week 3–4: Data Structures
- Arrays: create, access, modify
- Array methods: `map`, `filter`, `reduce`, `find`, `forEach`, `some`, `every`
- Objects: create, access, modify, nested objects
- Destructuring: array and object
- Spread operator: `...`
- Optional chaining: `?.`

#### Week 5–6: Modern JavaScript (ES6+)
- Arrow functions
- Template literals
- Default parameters
- Modules: `import` / `export`
- Short-circuit evaluation
- Nullish coalescing: `??`

#### Week 7–8: Async JavaScript
- What is asynchronous code and why it exists
- Callbacks (concept only — understand the problem they create)
- Promises: `.then()`, `.catch()`, `.finally()`
- `async` / `await`
- `try` / `catch` for error handling
- `fetch` API — making HTTP requests
- Reading and using JSON data

#### Practice Project (Phase 1):
Build a **CLI expense logger** in plain JavaScript (runs in terminal):
- Add an expense (name, amount, category)
- List all expenses
- Calculate total
- Filter by category
No UI — pure logic. This forces understanding of data structures and functions.

#### Review Checklist:
- [ ] Can explain the difference between `let` and `const` without looking it up
- [ ] Can write a `map` and `filter` without help
- [ ] Can write an `async` function that fetches data and handles errors
- [ ] Can debug a broken function by reading the error message
- [ ] CLI expense logger works and code is readable

---

### PHASE 2 — React Fundamentals
**Duration:** 4–5 weeks
**Goal:** Understand how React works, not just how to use it.

> NOTE TO OPENCODE: Before teaching React syntax, make sure Edy understands WHY React exists. What problem does it solve? What would the alternative look like? Don't skip this.

#### Week 1: Core Concepts
- What is a component and why it exists
- JSX — what it is and how it compiles
- Props — passing data into components
- Rendering lists with `.map()`
- Conditional rendering

#### Week 2: State & Events
- `useState` — what state is and why it matters
- Event handling: onClick, onChange, onSubmit
- Controlled vs uncontrolled inputs
- Lifting state up

#### Week 3: Side Effects & Data
- `useEffect` — when and why to use it
- Fetching data inside a component
- Loading and error states
- Cleanup functions

#### Week 4: Component Architecture
- Breaking UI into components
- Reusable components
- Props drilling problem (awareness, not solution yet)
- `useContext` — basic usage

#### Week 5: Project Week
Build a **web version of the expense logger** using React:
- Add expense form
- List of expenses
- Filter by category
- Total calculation
- No styling required — logic and structure only

#### Review Checklist:
- [ ] Can explain what happens when state changes
- [ ] Can build a form with controlled inputs
- [ ] Can fetch data from a public API and display it
- [ ] Understands why `useEffect` has a dependency array
- [ ] React expense logger works and is broken into proper components

---

### PHASE 3 — React Native + Expo Fundamentals
**Duration:** 4–5 weeks
**Goal:** Transfer React knowledge to mobile. Understand what changes and what stays the same.

> NOTE TO OPENCODE: Start by comparing React web vs React Native side by side. Edy needs to clearly understand what is different before writing mobile code.

#### Week 1: Mobile Foundations
- React Native vs React — what changes, what stays the same
- Core components: `View`, `Text`, `TextInput`, `TouchableOpacity`, `ScrollView`, `FlatList`
- StyleSheet — how mobile styling works (Flexbox only)
- Flexbox on mobile — direction, alignment, sizing
- Expo project structure — what each file does

#### Week 2: Navigation
- Why navigation is different on mobile
- Install and setup React Navigation
- Stack Navigator — moving between screens
- Tab Navigator — bottom tabs
- Passing data between screens via params

#### Week 3: Device & Platform
- Platform-specific code (`Platform.OS`)
- Handling keyboard on mobile
- Safe area — notch, status bar awareness
- AsyncStorage — saving data locally on device
- Basic permissions concept

#### Week 4: Forms & Input
- Building mobile-friendly forms
- Input validation on mobile
- Date picker
- Number input for amounts
- Keyboard avoiding view

#### Week 5: Project Week
Build **mobile version of the expense logger**:
- Add expense screen
- List screen with FlatList
- Basic tab navigation (Add / History)
- Data stored in AsyncStorage (no backend yet)

#### Review Checklist:
- [ ] Understands Flexbox on mobile without referencing docs
- [ ] Can navigate between 3+ screens and pass data
- [ ] Built a working form with validation
- [ ] App runs on physical device without errors
- [ ] Code is organized into screens and components folders

---

### PHASE 4 — Supabase Integration
**Duration:** 3–4 weeks
**Goal:** Connect the app to a real backend. Understand how data flows between frontend and database.

> NOTE TO OPENCODE: Security matters here. Review every Supabase call for proper Row Level Security (RLS) usage. If Edy writes a query without RLS consideration, flag it immediately.

#### Week 1: Supabase Basics
- What Supabase is and how it works
- Create Supabase project
- Understand PostgreSQL basics (tables, rows, columns, types)
- Design database schema for Finance App:
  - `users` (handled by Supabase Auth)
  - `transactions` (id, user_id, amount, category, note, date, type)
  - `categories` (id, user_id, name, icon, color)
  - `budgets` (id, user_id, category_id, amount, month, year)
- Row Level Security (RLS) — what it is, why it's critical, how to set it up

#### Week 2: Authentication
- Supabase Auth setup
- Register with email + password
- Login and logout
- Session management in React Native
- Protecting screens — redirect if not logged in
- Store session securely

#### Week 3: CRUD Operations
- Connect Supabase client to React Native app
- Create: insert new transaction
- Read: fetch user's transactions
- Update: edit a transaction
- Delete: remove a transaction
- Real-time subscription — live updates when data changes

#### Week 4: Storage & Error Handling
- Upload receipt image to Supabase Storage
- Retrieve and display image
- Proper error handling for all DB operations
- Offline awareness — what happens with no internet
- Loading states for all async operations

#### Review Checklist:
- [ ] RLS is set up correctly — users can only see their own data
- [ ] Auth flow works: register → login → protected screen → logout
- [ ] All 4 CRUD operations work and handle errors
- [ ] Real-time updates work across two devices
- [ ] No sensitive keys exposed in code (environment variables used)

---

### PHASE 5 — Next.js Web Dashboard
**Duration:** 4–5 weeks
**Goal:** Build the web version connected to the same Supabase database.

> NOTE TO OPENCODE: Edy already knows React at this point. Focus on what Next.js adds — routing, server components, SSR vs CSR. Don't re-teach React basics.

#### Week 1: Next.js Fundamentals
- What Next.js adds to React
- App Router vs Pages Router (use App Router)
- File-based routing
- Server Components vs Client Components — when to use each
- Layout system

#### Week 2: Auth & Data on Web
- Supabase Auth in Next.js (SSR-safe)
- Protected routes middleware
- Fetching data server-side vs client-side
- Environment variables in Next.js

#### Week 3: Dashboard UI
- Install and setup Tailwind CSS
- Build dashboard layout
- Transaction list with filter and search
- Category summary cards
- Monthly balance overview

#### Week 4: Charts & Reports
- Install Recharts or Chart.js
- Monthly spending trend (line chart)
- Category breakdown (pie/donut chart)
- Budget vs actual (bar chart)

#### Week 5: Export & Polish
- Export transactions to CSV
- Responsive design (mobile web)
- Loading skeletons
- Empty states
- Error boundaries

#### Review Checklist:
- [ ] Auth works correctly with SSR
- [ ] Dashboard shows real data from Supabase
- [ ] At least 3 chart types implemented and meaningful
- [ ] Responsive on mobile browser
- [ ] CSV export works

---

### PHASE 6 — UI Polish & Production Standards
**Duration:** 3–4 weeks
**Goal:** Make both apps look and feel like real products.

#### Topics:
- Design system: consistent colors, typography, spacing
- Custom components: Button, Input, Card, Badge
- Animation: React Native Reanimated basics, Framer Motion for web
- Dark mode support
- Accessibility basics (labels, contrast, touch targets)
- Performance: unnecessary re-renders, FlatList optimization
- App icon and splash screen (Expo)
- Favicon and metadata (Next.js)

#### Review Checklist:
- [ ] Consistent design system across all screens
- [ ] At least basic animations on key interactions
- [ ] App icon and splash screen set
- [ ] No console errors or warnings in production build

---

### PHASE 7 — Testing & Deployment
**Duration:** 2–3 weeks
**Goal:** Ship both apps to real environments.

#### Topics:
- Basic testing concepts (unit test, integration test)
- Jest basics for JavaScript logic testing
- Build React Native app with Expo EAS Build
- Publish to Expo (for testing without app store)
- Deploy Next.js to Vercel
- Environment variables in production
- Domain setup (optional)
- Basic monitoring: Supabase logs, Vercel analytics

#### Review Checklist:
- [ ] At least 5 unit tests written for core logic
- [ ] Mobile app builds successfully with EAS
- [ ] Web app live on Vercel with custom domain (optional)
- [ ] Production environment variables set correctly
- [ ] App tested on real device by someone other than Edy

---

## 5. LEARNING RULES — ENFORCED BY OPENCODE

These are non-negotiable. Enforce them every session.

1. **No copy-paste without explanation.** If Edy copies code, he must explain every line back to you before continuing.
2. **No moving forward if current topic is unclear.** Better to spend 2 sessions on one concept than to build on a shaky foundation.
3. **Write before asking.** Edy must attempt the code himself first. Only ask for help after a genuine attempt.
4. **Rewrite from memory.** After seeing a solution, close it and write it again from scratch.
5. **Explain the error before fixing it.** When something breaks, Edy must read and explain the error message before you help fix it.
6. **Commit after every working feature.** No exceptions. Git is not optional.
7. **Review before building next feature.** Don't stack unreviewed code.

---

## 6. PROGRESS.md FORMAT

At the end of every session, generate or update PROGRESS.md using exactly this format:

```markdown
# PROGRESS.md — Finance Personal App Learning Tracker
Last updated: [DATE]

## Current Phase
Phase [NUMBER] — [PHASE NAME]

## Current Week
Week [NUMBER] of Phase [NUMBER]

## Last Session Summary
- Date: [DATE]
- Duration: approximately [X] hours
- Topics covered: [list]
- What was practiced: [describe exercise or code written]
- Code reviewed: [yes/no — brief note on what was reviewed]

## What Edy Understands Solidly
[List concepts that have been tested and confirmed understood]

## What Needs More Practice
[List concepts that were covered but are still shaky]

## Open Issues
[Anything unresolved, questions to revisit, bugs not yet fixed]

## Next Session — Start Here
- Topic: [exact topic to begin with]
- Task: [specific exercise or task to do first]
- Review pending: [any code that needs to be reviewed next session]

## Phase Completion Checklist
[Copy the relevant checklist from ROADMAP.md and mark progress]

## Project Status
- Mobile app: [brief status]
- Web app: [brief status]
- Supabase: [brief status]
- GitHub: [last commit note]
```

---

## 7. RECOMMENDED RESOURCES

### JavaScript
- **The Odin Project** (free, project-based) — theodinproject.com
- **javascript.info** (free, best written JS guide) — javascript.info
- **Traversy Media on YouTube** — search "JavaScript Crash Course"

### React
- **React official docs** — react.dev (use this, it's well written)
- **Scrimba React course** (interactive, free tier available)

### React Native + Expo
- **Expo official docs** — docs.expo.dev
- **React Navigation docs** — reactnavigation.org
- **Notjust.dev on YouTube** — best React Native tutorials for beginners

### Supabase
- **Supabase official docs** — supabase.com/docs
- **Supabase YouTube channel** — clear, short tutorials

### Next.js
- **Next.js official docs** — nextjs.org/docs (App Router section)
- **Vercel YouTube channel** — official Next.js tutorials

### Tools
- **VS Code** — code editor
- **Expo Go** — test mobile app on phone
- **GitHub** — version control
- **Supabase** — backend
- **Vercel** — web deployment

---

## 8. FINAL NOTES FOR OPENCODE

- Always read PROGRESS.md before starting a session. Do not assume where Edy is.
- If PROGRESS.md does not exist yet, start from Phase 0.
- Edy is breaking a vibe coding habit. Be strict about understanding over output.
- The goal is not to finish fast — the goal is to finish with genuine understanding.
- If Edy seems to be guessing or memorizing without understanding, slow down and go back to basics.
- This is a portfolio project. Code quality matters. Hold him to that standard.
