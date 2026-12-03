# 💬 Community Discussion Forum with Real-Time Chat

A full-stack community platform that combines online discussions, threaded comments, voting, and real-time messaging in one application.

The platform allows users to create communities, share knowledge, participate in discussions, communicate through live chat, and receive notifications.

## 🚀 Project Overview

The Community Discussion Forum with Real-Time Chat is designed to provide a unified communication platform inspired by modern community applications such as Reddit, Discord, and Discourse.

It combines asynchronous forum discussions with real-time communication features.

### Key Objectives

- Build an interactive online community.
- Enable users to create and participate in discussions.
- Provide real-time messaging and communication.
- Support secure user authentication.
- Implement search and notification functionality.
- Provide moderation tools for community management.

## ✨ Features

### 1. User Authentication
- User registration and login.
- JWT-based authentication.
- Secure password hashing.
- User profiles and roles.

### 2. Community Forum
- Create, edit, and delete posts.
- Comment and threaded replies.
- Categories and tags.
- Upvotes and downvotes.
- Discussion feed.

### 3. Real-Time Chat
- Public chat channels.
- Direct messages.
- Instant message delivery.
- Online presence indicators.
- Typing indicators.

### 4. Notifications
- New comment notifications.
- Reply notifications.
- Mention notifications.
- Direct message notifications.

### 5. Search
- Search discussions.
- Search posts and comments.
- Filter discussions by categories and tags.

### 6. Moderation
- Report inappropriate content.
- Moderator dashboard.
- Approve or reject reports.
- Role-based permissions.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Next.js | Frontend |
| React | User interface |
| Tailwind CSS | Styling |
| NestJS | Backend API |
| TypeScript | Programming language |
| PostgreSQL | Database |
| Prisma ORM | Database management |
| Socket.IO | Real-time communication |
| Redis | Real-time adapter and caching |
| Meilisearch | Search engine |
| BullMQ | Background jobs |
| JWT | Authentication |
| Docker | Containerization |
| Git & GitHub | Version control |

## 📁 Project Structure

```text
Community Discussion Forum with Real-Time Chat/
│
├── apps/
│   ├── web/                 # Next.js frontend
│   ├── api/                 # NestJS backend
│   └── ws/                  # Socket.IO server
│
├── infra/
│   ├── docker-compose.yml
│   ├── postgres/
│   ├── redis/
│   └── meilisearch/
│
├── docs/
│   ├── PROJECT_OVERVIEW.md
│   ├── ARCHITECTURE.md
│   ├── API_DOCUMENTATION.md
│   └── DATABASE_DESIGN.md
│
├── scripts/
│   ├── setup.ps1
│   └── seed.ps1
│
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

Install the following software:

- Node.js 20.9 or newer
- npm
- Git
- Docker Desktop

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate into the project:

```bash
cd "Community Discussion Forum with Real-Time Chat"
```

### Step 2: Install Frontend Dependencies

```bash
cd apps/web
npm install
```

### Step 3: Install Backend Dependencies

Open another terminal:

```bash
cd
![alt text](<Screenshot (834).png>) ![alt text](<Screenshot (835).png>) ![alt text](<Screenshot (836).png>) ![alt text](<Screenshot (837).png>) ![alt text](<Screenshot (838).png>) ![alt text](<Screenshot (839).png>)