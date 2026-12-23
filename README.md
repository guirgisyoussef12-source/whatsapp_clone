# WhatsApp Clone

A real-time chat application with a REST API and WebSocket messaging, built with Django and Django Channels, with a React client.

## Features

- JWT authentication (register, login, token refresh)
- Private and group chats
- Real-time messaging and typing indicators over WebSockets
- Read receipts (single and bulk)
- User search and profiles
- Interactive API documentation (Swagger UI)

## Tech Stack

| Layer | Technology |
|-------|------------|
| Backend | Django, Django REST Framework, Django Channels, Daphne |
| Data | PostgreSQL, Redis (channel layer) |
| Auth | Simple JWT |
| Frontend | React 18, Vite |
| Infrastructure | Docker, Docker Compose |

## Architecture

```
React client ──HTTP──────> Daphne (Django REST API) ──> PostgreSQL
             ──WebSocket─> Daphne (Django Channels) ──> Redis
```

## Getting Started

Requirements: Docker with Docker Compose, and Node.js 18+ for the frontend.

```bash
git clone https://github.com/guirgisyoussef12-source/whatsapp_clone.git
cd whatsapp_clone
cp .env.example .env
docker compose up --build -d
docker compose exec web python manage.py migrate
```

- API: http://localhost:8001/api/
- Swagger UI: http://localhost:8001/api/docs/

Run the frontend:

```bash
cd frontend
npm install
npm run dev
```

The client runs on http://localhost:3000.

## Running Tests

```bash
docker compose exec web python manage.py test
```

## API Overview

All endpoints except register, login and refresh require `Authorization: Bearer <access_token>`.

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register/` | Create an account |
| POST | `/api/auth/login/` | Get access and refresh tokens |
| POST | `/api/auth/refresh/` | Refresh the access token |
| GET | `/api/auth/me/` | Current user |
| GET | `/api/auth/users/?username=` | Search users |
| GET, PATCH | `/api/chat/profiles/me/` | View or update your profile |
| GET, POST | `/api/chat/chats/` | List or create chats |
| GET, PATCH, DELETE | `/api/chat/chats/{id}/` | Manage a chat |
| GET | `/api/chat/chats/{id}/messages/` | Chat history |
| POST | `/api/chat/chats/{id}/add_member/` | Add a group member |
| POST | `/api/chat/chats/{id}/leave/` | Leave a chat |
| GET, POST | `/api/chat/messages/` | List or send messages |
| POST | `/api/chat/messages/{id}/mark_read/` | Mark as read |
| POST | `/api/chat/messages/mark_read_bulk/` | Mark several as read |
| DELETE | `/api/chat/messages/{id}/` | Delete your own message |

## WebSocket

```
ws://localhost:8001/ws/chats/{chat_id}/?token=<access_token>
```

Send:

```json
{"type": "message", "content": "Hello!"}
{"type": "typing"}
```

| Close code | Reason |
|------------|--------|
| 4001 | Missing token |
| 4002 | Invalid or expired token |
| 4003 | Not a member of this chat |
| 4004 | Chat was deleted |

## Roadmap

- [ ] Unread message count per chat
- [ ] Message search
- [ ] File and image attachments
- [ ] Push notifications
