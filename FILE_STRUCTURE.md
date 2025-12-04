# Mini Team Chat Application - File Structure

## 📁 Project Overview

\`\`\`
cosmic-magnetar/
├── backend/                    # Express + Socket.io server
├── frontend/                   # Next.js application
├── README.md                   # Project documentation
└── DEPLOYMENT.md              # Deployment guide
\`\`\`

## 🔧 Backend Structure

\`\`\`
backend/
├── src/
│   ├── models/                # Database models (Mongoose schemas)
│   │   ├── User.ts           # User model with auth
│   │   ├── Channel.ts        # Channel model
│   │   └── Message.ts        # Message model
│   │
│   ├── routes/               # API endpoints
│   │   ├── auth.ts          # Authentication routes
│   │   ├── channels.ts      # Channel management
│   │   └── messages.ts      # Message operations
│   │
│   ├── middleware/           # Express middleware
│   │   └── auth.ts          # JWT verification
│   │
│   ├── socket/              # WebSocket handlers
│   │   └── index.ts         # Socket.io event handlers
│   │
│   └── index.ts             # Server entry point
│
├── node_modules/            # Dependencies (auto-generated)
├── dist/                    # Compiled TypeScript (auto-generated)
├── package.json             # Dependencies & scripts
├── tsconfig.json           # TypeScript config
├── .env.example            # Environment template
├── .env                    # Environment variables (YOU NEED TO CREATE THIS)
└── .gitignore             # Git ignore rules
\`\`\`

### Backend Files Explained

**Models** (Database Schemas):
- \`User.ts\` - User accounts with password hashing
- \`Channel.ts\` - Chat channels with members
- \`Message.ts\` - Chat messages with timestamps

**Routes** (REST API):
- \`auth.ts\` - Signup, login, token refresh
- \`channels.ts\` - Create, join, leave channels
- \`messages.ts\` - Send and fetch messages

**Socket** (Real-time):
- \`index.ts\` - WebSocket events for messaging, typing, presence

**Entry Point**:
- \`index.ts\` - Express server + Socket.io setup

## 🎨 Frontend Structure

\`\`\`
frontend/
├── src/
│   ├── app/                  # Next.js App Router
│   │   ├── page.tsx         # Home/Auth page
│   │   ├── chat/
│   │   │   └── page.tsx     # Main chat page
│   │   ├── layout.tsx       # Root layout (auto-generated)
│   │   └── globals.css      # Global styles
│   │
│   ├── components/          # React components
│   │   ├── AuthForm.tsx    # Login/Signup form
│   │   ├── Sidebar.tsx     # Channel list + user profile
│   │   ├── ChatArea.tsx    # Message display
│   │   └── MessageInput.tsx # Message composition
│   │
│   ├── lib/                # Utilities
│   │   ├── api.ts         # Axios API client
│   │   └── socket.ts      # Socket.io client
│   │
│   └── store/             # State management
│       ├── authStore.ts   # Authentication state
│       └── chatStore.ts   # Chat state
│
├── public/                # Static assets
├── node_modules/          # Dependencies (auto-generated)
├── .next/                # Build output (auto-generated)
├── package.json          # Dependencies & scripts
├── tsconfig.json        # TypeScript config
├── next.config.ts       # Next.js config
├── tailwind.config.ts   # Tailwind config (auto-generated)
├── postcss.config.mjs   # PostCSS config (auto-generated)
├── env-template.txt     # Environment template
├── .env.local           # Environment variables (YOU NEED TO CREATE THIS)
└── .gitignore          # Git ignore rules
\`\`\`

### Frontend Files Explained

**Pages**:
- \`app/page.tsx\` - Landing page with authentication
- \`app/chat/page.tsx\` - Main chat interface

**Components**:
- \`AuthForm.tsx\` - Handles login and signup
- \`Sidebar.tsx\` - Shows channels and user info
- \`ChatArea.tsx\` - Displays messages with pagination
- \`MessageInput.tsx\` - Text input with typing indicators

**Libraries**:
- \`api.ts\` - HTTP requests with auto token refresh
- \`socket.ts\` - WebSocket connection manager

**State**:
- \`authStore.ts\` - User authentication state
- \`chatStore.ts\` - Channels, messages, online users

**Styles**:
- \`globals.css\` - Dark theme, glassmorphism, animations

## 📄 Documentation Files

\`\`\`
cosmic-magnetar/
├── README.md              # Complete project documentation
├── DEPLOYMENT.md         # Step-by-step deployment guide
└── env-template.txt      # Environment variable examples
\`\`\`

## 🔑 Key Files You Need to Configure

### 1. Backend Environment (\`backend/.env\`)
\`\`\`env
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/team-chat
JWT_SECRET=your-super-secret-jwt-key
JWT_REFRESH_SECRET=your-super-secret-refresh-key
PORT=5000
NODE_ENV=development
FRONTEND_URL=http://localhost:3000
\`\`\`

### 2. Frontend Environment (\`frontend/.env.local\`)
\`\`\`env
NEXT_PUBLIC_API_URL=http://localhost:5000
NEXT_PUBLIC_WS_URL=http://localhost:5000
\`\`\`

## 📊 File Count Summary

| Category | Count | Description |
|----------|-------|-------------|
| Backend Models | 3 | User, Channel, Message |
| Backend Routes | 3 | Auth, Channels, Messages |
| Backend Socket | 1 | WebSocket handlers |
| Frontend Pages | 2 | Home, Chat |
| Frontend Components | 4 | Auth, Sidebar, Chat, Input |
| Frontend Stores | 2 | Auth, Chat |
| Frontend Libs | 2 | API, Socket |
| Config Files | 8 | package.json, tsconfig, etc. |
| Documentation | 3 | README, DEPLOYMENT, template |
| **Total** | **28** | **Core project files** |

## 🚀 Quick Navigation

### To edit backend logic:
- Authentication: \`backend/src/routes/auth.ts\`
- Channels: \`backend/src/routes/channels.ts\`
- Messages: \`backend/src/routes/messages.ts\`
- Real-time: \`backend/src/socket/index.ts\`

### To edit frontend UI:
- Login page: \`frontend/src/app/page.tsx\`
- Chat page: \`frontend/src/app/chat/page.tsx\`
- Styling: \`frontend/src/app/globals.css\`
- Components: \`frontend/src/components/\`

### To configure:
- Backend env: \`backend/.env\`
- Frontend env: \`frontend/.env.local\`
- Dependencies: \`package.json\` files

## 📝 Notes

- **node_modules/**: Auto-generated, contains all dependencies (don't edit)
- **dist/**: Auto-generated, compiled TypeScript output (don't edit)
- **.next/**: Auto-generated, Next.js build output (don't edit)
- **.env files**: Not in git, you must create them manually
- **.gitignore**: Prevents sensitive files from being committed

---

**All source code is in \`src/\` directories. Start there!**
