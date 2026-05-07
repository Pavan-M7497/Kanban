# KanbanPro - SaaS Kanban Workspace

A sleek, real-time Kanban board application built with HTML, CSS, JavaScript, and Firebase.

## Features
- **Real-Time Synchronization:** Board updates instantly across all connected clients.
- **Collaborative Workspaces:** Create personal or team workspaces and invite members via email.
- **Drag-and-Drop:** Intuitive task management with drag-and-drop interactions.
- **Productivity Dashboard:** Track your progress with automated statistics and visual progress indicators.
- **Authentication:** Secure user login and registration powered by Firebase Authentication.

## Project Structure
```text
Kanban Board/
├── frontend/
│   └── index.html      # Main application interface and logic
├── backend/            # Reserved for Firebase Cloud Functions / custom backend
├── .gitignore
└── README.md
```

## Setup & Running Locally
1. Clone this repository.
2. Open `frontend/index.html` in any modern web browser.
3. To configure your own Firebase project, update the `firebaseConfig` object inside `index.html`.

## Built With
- Vanilla JavaScript, HTML5, CSS3
- FontAwesome Icons
- Firebase (Auth, Firestore)
