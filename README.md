# Day-Code — AI IDE

<img width="1672" height="941" alt="Day-Code" src="https://github.com/user-attachments/assets/8bd0d70b-fc21-487d-9eb6-8517b940f5d2" />

<p align="center">
  <strong>An AI-powered cloud IDE for modern software development.</strong>
</p>

<p align="center">
  Write, understand, edit, and manage code with an intelligent AI development workspace built for the browser.
</p>

---

## Overview

**Day-Code** is an AI-powered browser-based IDE designed to bring modern AI-assisted development into a single workspace.

It combines a powerful code editor, AI code suggestions, conversational assistance, quick code editing, project management, file management, and real-time application infrastructure.

Day-Code is inspired by modern AI development environments and focuses on making software development faster by allowing developers to work with AI directly inside their coding environment.

---

## ✨ Features

### 🤖 AI-Powered Development

* AI-powered code suggestions
* Real-time ghost-text completions
* Natural-language code editing
* `Cmd + K` quick edit workflow
* Selection-based AI actions
* Conversational AI coding assistant
* Context-aware development assistance

### 💻 Advanced Code Editor

* CodeMirror 6
* Syntax highlighting
* JavaScript
* TypeScript
* HTML
* CSS
* JSON
* Markdown
* Python
* Line numbers
* Code folding
* Bracket matching
* Indentation guides
* Multi-cursor editing
* Minimap
* Tab-based file navigation

### 📁 Project & File Management

* Create projects
* File explorer
* Folder hierarchy
* Create files and folders
* Rename files and folders
* Delete files and folders
* File type icons
* Automatic saving
* Multi-file editing
* Project-based workspace

### 💬 AI Chat

* Conversational AI assistant
* Persistent conversations
* Coding-focused assistance
* Code explanations
* Debugging assistance
* Refactoring assistance
* Natural-language development workflow

### ⚡ Real-Time Infrastructure

* Real-time data synchronization
* Optimistic UI updates
* Reactive application state
* Background task processing
* Event-driven architecture

### 🔐 Authentication

* Secure user authentication
* Protected application routes
* User-specific projects
* GitHub OAuth support

---

## 🏗️ Architecture

Day-Code follows a modular architecture separating the frontend, real-time database, AI layer, authentication, and background processing.

```text
                         ┌──────────────────────┐
                         │      Day-Code UI     │
                         │   Next.js + React     │
                         └──────────┬───────────┘
                                    │
                 ┌──────────────────┼──────────────────┐
                 │                  │                  │
                 ▼                  ▼                  ▼
          ┌────────────┐     ┌────────────┐     ┌─────────────┐
          │   Clerk    │     │   Convex   │     │  AI Layer   │
          │    Auth    │     │ Real-time  │     │ Claude /    │
          │            │     │ Database   │     │ Gemini      │
          └────────────┘     └─────┬──────┘     └──────┬──────┘
                                   │                   │
                                   ▼                   ▼
                            ┌────────────┐      ┌────────────┐
                            │  Inngest   │      │ AI Coding  │
                            │ Background │      │ Features   │
                            │   Jobs     │      │            │
                            └────────────┘      └────────────┘
                                   │
                                   ▼
                            ┌────────────┐
                            │  Projects  │
                            │  & Files   │
                            └────────────┘
```

---

## 🛠️ Tech Stack

| Category        | Technology      |
| --------------- | --------------- |
| Framework       | Next.js         |
| Frontend        | React           |
| Language        | TypeScript      |
| Styling         | Tailwind CSS    |
| Code Editor     | CodeMirror 6    |
| Database        | Convex          |
| Background Jobs | Inngest         |
| AI              | Claude / Gemini |
| Authentication  | Clerk           |
| Code Execution  | WebContainer    |
| Terminal        | xterm.js        |
| UI              | shadcn/ui       |
| Components      | Radix UI        |

---

## 📂 Project Structure

```text
src/
├── app/
│   ├── api/
│   │   ├── messages/
│   │   ├── suggestion/
│   │   └── quick-edit/
│   │
│   └── projects/
│
├── components/
│   ├── ui/
│   └── ai-elements/
│
├── features/
│   ├── auth/
│   ├── conversations/
│   ├── editor/
│   │   └── extensions/
│   ├── preview/
│   └── projects/
│
├── inngest/
└── lib/

convex/
├── schema.ts
├── projects.ts
├── files.ts
├── conversations.ts
└── system.ts
```

---

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

* Node.js 20+
* npm or pnpm

You will also need:

* Clerk account
* Convex account
* Inngest account
* Anthropic or Google AI API key

Optional:

* Firecrawl
* Sentry

---

## 1. Clone the Repository

```bash
git clone https://github.com/your-username/day-code.git

cd day-code
```

---

## 2. Install Dependencies

```bash
npm install
```

---

## 3. Configure Environment Variables

Create your environment file:

```bash
cp .env.example .env.local
```

Configure the required variables:

```env
# Clerk
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=

# Convex
NEXT_PUBLIC_CONVEX_URL=
CONVEX_DEPLOYMENT=
DAY_CODE_CONVEX_INTERNAL_KEY=

# AI Provider
ANTHROPIC_API_KEY=
GOOGLE_GENERATIVE_AI_API_KEY=

# Optional
FIRECRAWL_API_KEY=
SENTRY_DSN=
```

You can configure either Anthropic or Google as the AI provider.

---

## 4. Start Convex

```bash
npx convex dev
```

Keep the Convex development server running.

---

## 5. Start Day-Code

Open another terminal:

```bash
npm run dev
```

---

## 6. Start Inngest

Open another terminal:

```bash
npx inngest-cli@latest dev
```

---

## 7. Open the Application

Visit:

```text
http://localhost:3000
```

Sign in and create your first project.

---

## 🧠 AI Capabilities

Day-Code integrates AI directly into the development workflow.

### AI Code Suggestions

The editor can provide contextual code suggestions while you type.

Suggestions are presented directly inside the editor, allowing developers to continue coding without switching between applications.

### Quick Edit

Select code and use:

```text
Cmd + K
```

to provide a natural-language instruction.

Example:

```text
Convert this function to TypeScript
```

Another example:

```text
Add error handling to this API request
```

The AI generates the requested modification based on the selected code.

### AI Coding Assistant

Developers can communicate with the AI assistant through a conversational interface.

Use it to:

* Explain code
* Debug errors
* Refactor code
* Generate functions
* Understand unfamiliar files
* Improve existing implementations
* Ask development questions

---

## 📁 File System

Day-Code provides a familiar project-based file system.

Supported operations include:

* Create files
* Create folders
* Rename files
* Rename folders
* Delete files
* Delete folders
* Navigate directories
* Open multiple files
* Switch between tabs
* Automatically save changes

---

## ⚡ Real-Time Data

Convex provides the real-time data layer for Day-Code.

This enables:

* Reactive queries
* Instant updates
* Optimistic updates
* Real-time project state
* Real-time file operations

The application can keep the editor and backend state synchronized without traditional polling.

---

## 🔄 Background Processing

Inngest is used for background and event-driven operations.

This architecture allows Day-Code to handle tasks without blocking the main application interface.

Potential workloads include:

* AI processing
* Background jobs
* Long-running operations
* Event-driven workflows

---

## 🔐 Authentication

Authentication is handled using Clerk.

The authentication layer provides:

* User authentication
* Protected routes
* Secure sessions
* GitHub OAuth
* User-specific projects
* Access-controlled application areas

---

## 🔮 Future Development

Day-Code is designed to evolve into a complete AI development environment.

Planned capabilities include:

* AI coding agent
* Autonomous file modification
* Integrated terminal
* Browser-based code execution
* Live application preview
* WebContainer integration
* GitHub import and export
* AI-powered project generation
* Advanced agent workflows
* Improved AI context management
* Multi-file agent operations

---

## 🎯 Project Vision

The goal of **Day-Code** is to create a complete AI-native development environment where developers can build software without constantly switching between their editor, browser, terminal, documentation, and AI assistant.

The long-term vision is a workspace where AI can understand the project, assist with development, modify files, execute applications, debug issues, and help developers move from an idea to a working product faster.

---

## 📜 Available Scripts

```bash
# Start development server
npm run dev

# Build production application
npm run build

# Start production server
npm run start

# Run ESLint
npm run lint
```

Development services:

```bash
# Convex
npx convex dev

# Inngest
npx inngest-cli@latest dev
```

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome.

To contribute:

```bash
git checkout -b feature/your-feature

git add .

git commit -m "Add your feature"

git push origin feature/your-feature
```

Then open a pull request.

---

## 📄 License

This project is intended for educational and development purposes.

Please review the repository license before using the project or its source code in production.
