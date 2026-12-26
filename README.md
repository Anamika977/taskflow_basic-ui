# TaskFlow — Modern Task Manager UI

A clean, responsive task management web app built with **vanilla HTML, CSS & JavaScript**.  
Perfect for showcasing UI/UX skills, responsive design, state management, and modern CSS techniques in interviews.

---

## Live Demo

Just open `index.html` in any modern browser. No build step required.

---

## Features

| Feature              | Description                                      |
|----------------------|--------------------------------------------------|
| Add / Edit / Delete  | Full CRUD for tasks                              |
| Priority Levels      | High / Medium / Low with color badges            |
| Filters              | All / Active / Completed                         |
| Stats Dashboard      | Live counts of Total, Active, Completed tasks    |
| Dark / Light Mode    | Theme toggle with system preference detection    |
| Local Storage        | Tasks & theme persist across page reloads        |
| Responsive Design    | Works on mobile, tablet, and desktop             |
| Smooth Animations    | Slide-in on add, fade-out on delete              |
| Accessibility        | ARIA labels, keyboard-friendly, semantic HTML    |

---

## Tech Stack

- **HTML5** — Semantic structure
- **CSS3** — Custom properties (CSS variables), Flexbox, Grid, transitions
- **Vanilla JavaScript** — No frameworks, pure DOM manipulation
- **localStorage API** — Client-side persistence
- **Google Fonts** — Inter typeface

---

## Project Structure

```
taskflow-ui/
├── index.html      # Markup & structure
├── styles.css      # All styling + theme system
├── script.js       # Application logic
└── README.md       # This file
```

---

## How to Run

1. Unzip the folder
2. Open `index.html` in Chrome / Firefox / Edge
3. That’s it — no npm, no server needed

---

## How to Explain This in an Interview

### 1. Problem Statement
> “I built a modern task manager UI to demonstrate clean component design, state management, and responsive layouts without relying on any framework.”

### 2. Key Technical Decisions
- **CSS Variables for theming** → Easy light/dark mode switching
- **localStorage** → Persistence without a backend
- **Unidirectional data flow** → State lives in a single array, UI re-renders from state
- **Event delegation & clean separation** → HTML / CSS / JS clearly separated

### 3. Challenges & Solutions
- Keeping the UI in sync after every action → Central `renderTasks()` function
- Smooth delete animation → CSS class + `setTimeout` before removing from state
- Mobile-friendly form → Flexbox + media queries

### 4. What I Would Improve Next
- Convert to React / Vue for component reusability
- Add drag-and-drop reordering
- Add categories / due dates
- Deploy on Vercel / Netlify

---

## Screenshots Ideas for Portfolio

1. Light mode with a few tasks
2. Dark mode
3. Mobile view
4. Empty state

---

## Author

Built as an interview project to demonstrate UI development fundamentals.
