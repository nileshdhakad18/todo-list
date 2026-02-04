# Todo Application

A full-stack Todo application built with Next.js 16, Supabase, and TypeScript.

## Features

- **User Authentication**: Sign up and login with email/password
- **Secure Session Management**: Session management via Supabase Auth
- **CRUD Operations**: Create, read, update, and delete todos
- **Protected Routes**: Only authenticated users can access the todo app
- **Real-time Sync**: Todos are synced with Supabase in real-time
- **Responsive Design**: Mobile-friendly UI with Tailwind CSS

## Architecture

### Frontend
- **Framework**: Next.js 16 with App Router
- **Styling**: Tailwind CSS with shadcn/ui components
- **State Management**: Client-side state with React hooks and Supabase client

### Backend
- **Database**: Supabase (PostgreSQL)
- **Authentication**: Supabase Auth with email/password
- **API**: Server Actions and Supabase client SDK

## Database Schema

### users table
- Created automatically by Supabase Auth
- Stores user authentication data

### todos table
- `id`: UUID primary key
- `user_id`: Foreign key to auth.users
- `title`: Text field for todo title
- `completed`: Boolean flag for completion status
- `created_at`: Timestamp of creation

### Security
- Row Level Security (RLS) enabled on todos table
- Users can only access their own todos
- Policies ensure data isolation

## Getting Started

### Prerequisites
- Node.js 18+ 
- Supabase account with a project created

### Environment Variables
Set these in your Vercel project settings:
- `NEXT_PUBLIC_SUPABASE_URL`: Your Supabase project URL
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`: Your Supabase public key
- `SUPABASE_SERVICE_ROLE_KEY`: Your Supabase service role key (for server operations)

### File Structure
```
app/
  auth/
    login/page.tsx          # Login page
    sign-up/page.tsx        # Sign up page
    sign-up-success/page.tsx # Confirmation page
    error/page.tsx          # Error page
    layout.tsx              # Auth layout
  page.tsx                  # Main todo app (protected)
  layout.tsx                # Root layout
  globals.css               # Global styles
lib/
  supabase/
    client.ts               # Client-side Supabase setup
    server.ts               # Server-side Supabase setup
    proxy.ts                # Session refresh handler
proxy.ts                    # Middleware for session management
scripts/
  setup-todos.sql          # Database schema setup
```

## Key Components

### Authentication Flow
1. User navigates to `/auth/sign-up` or `/auth/login`
2. Credentials are sent to Supabase Auth
3. On success, user is redirected to the todo app
4. Middleware refreshes session tokens automatically

### Todo Management
1. User adds a new todo via the input field
2. Todo is inserted into the database with RLS protection
3. List is automatically refreshed
4. Users can toggle completion or delete todos

## Security Features

- **Row Level Security (RLS)**: Each user can only see their own todos
- **Session Management**: Secure cookie-based sessions via middleware
- **Protected Routes**: Unauthenticated users are redirected to login
- **Password Hashing**: Passwords are hashed by Supabase Auth

## Development

To work on this project locally:

```bash
# Install dependencies
npm install

# Set up environment variables in .env.local
NEXT_PUBLIC_SUPABASE_URL=your_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_key
SUPABASE_SERVICE_ROLE_KEY=your_role_key

# Run the development server
npm run dev
```

Visit http://localhost:3000 to access the application.

## Deployment

The application is ready to deploy on Vercel:

1. Connect your GitHub repository
2. Add environment variables in Vercel settings
3. Deploy with `git push`

Alternatively, download the code and use the shadcn CLI to set up a new project locally.
