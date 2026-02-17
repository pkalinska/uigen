# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

UIGen is an AI-powered React component generator with live preview. Users describe components in natural language, and the app generates React code using Claude AI (or a mock provider if no API key is set). Generated components are stored in a virtual file system and rendered in real-time using an iframe with Babel transformation.

## Development Commands

### Setup
```bash
npm run setup                # Install deps + Prisma generate + migrate
```

### Development
```bash
npm run dev                  # Start dev server with Turbopack (port 3000)
npm run dev:daemon          # Start dev server in background, logs to logs.txt
```

### Build & Production
```bash
npm run build               # Build for production
npm start                   # Start production server
```

### Testing & Linting
```bash
npm test                    # Run Vitest tests
npm run lint                # Run ESLint
```

### Database
```bash
npx prisma generate         # Generate Prisma client
npx prisma migrate dev      # Run migrations
npm run db:reset            # Reset database (force)
```

The Prisma client is generated to `src/generated/prisma` (not the default location).

## Architecture

### Virtual File System
The core of UIGen is `VirtualFileSystem` (src/lib/file-system.ts), which maintains an in-memory file tree using `Map<string, FileNode>`. Files are never written to disk. The VFS provides:
- Standard file operations (create, read, update, delete, rename)
- Text editor commands (view, str_replace, insert) used by the AI
- Serialization/deserialization for persisting to the database

The VFS is reconstructed on each request and passed to AI tools.

### AI Integration Flow
1. **src/app/api/chat/route.ts**: Main chat endpoint that accepts messages and serialized VFS
2. **src/lib/provider.ts**: Returns either Claude API client or `MockLanguageModel` if no API key is set
3. **src/lib/prompts/generation.tsx**: System prompt instructing AI to create React components
4. **src/lib/tools/**: Zod-based tool definitions for file manipulation:
   - `str-replace.ts`: Text editing commands (view, create, str_replace, insert)
   - `file-manager.ts`: File operations (not yet examined, but referenced)
5. **onFinish callback**: Saves messages and VFS state to database for authenticated users

### Live Preview System
1. **src/lib/transform/jsx-transformer.ts**: Transforms JSX/TSX to browser-compatible JavaScript using Babel standalone
   - Handles TypeScript, React JSX, import path resolution
   - Creates import maps for ES modules
   - Detects missing imports and CSS files
2. **src/components/preview/PreviewFrame.tsx**: Renders components in an iframe
   - Auto-detects entry point (/App.jsx, /App.tsx, etc.)
   - Injects transformed code with importmaps
   - Provides hot reload on file changes
3. **src/lib/contexts/file-system-context.tsx**: React context managing VFS state and triggering re-renders

### Authentication & Data Persistence
- **JWT-based auth** (src/lib/auth.ts): Handles session creation/verification using `jose`
- **Middleware** (src/middleware.ts): Protects API routes requiring authentication
- **Anonymous work tracking** (src/lib/anon-work-tracker.ts): Tracks work for non-authenticated users
- **Prisma schema** (prisma/schema.prisma):
  - SQLite database at `prisma/dev.db`
  - User model (id, email, password, timestamps)
  - Project model (id, name, messages JSON, data JSON for VFS, userId, timestamps)
  - Projects store serialized messages array and VFS state as JSON strings

### Frontend Structure
- **Next.js 15 App Router** with React 19
- **Tailwind CSS v4** for styling
- **shadcn/ui components** (src/components/ui/) built on Radix UI
- **Main pages**:
  - `src/app/page.tsx`: Landing page
  - `src/app/[projectId]/page.tsx`: Project workspace with chat/editor/preview
  - `src/app/main-content.tsx`: Main UI layout
- **Component organization**:
  - `src/components/auth/`: Authentication UI
  - `src/components/chat/`: Chat interface components
  - `src/components/editor/`: Code editor using Monaco
  - `src/components/preview/`: Preview iframe wrapper

## Important Implementation Details

### File Path Conventions
All generated files use absolute paths starting with `/`. The AI must use `@/` import alias for local files:
```javascript
// Correct
import Calculator from '@/components/Calculator'
// Incorrect
import Calculator from './components/Calculator'
```

### Entry Point Requirements
Every project MUST have `/App.jsx` as the root file that exports a React component as default. The preview system searches for entry points in this order:
1. /App.jsx
2. /App.tsx
3. /index.jsx
4. /index.tsx
5. /src/App.jsx
6. /src/App.tsx

### Mock Provider Behavior
When `ANTHROPIC_API_KEY` is not set in `.env`, the mock provider generates static components (Counter, ContactForm, or Card) based on keywords in the user prompt. It goes through 4 steps: create App.jsx, create component, enhance component, finish. This allows development/testing without API costs.

### Database Schema Notes
- Generated Prisma client is output to `src/generated/prisma` (custom location)
- Project `messages` and `data` fields are TEXT columns storing JSON
- User passwords are hashed with bcrypt before storage
- Projects cascade delete when user is deleted

## Testing
Tests use Vitest with jsdom environment. Example test file: `src/lib/__tests__/file-system.test.ts`
