# Student Cyber Safety Platform

## Overview
A full-stack web application for students to report cyberbullying, online fraud, and data theft with AI-powered assistance and real-time communication with faculty and parents.

## Project Architecture

### Tech Stack
- **Frontend**: React + TypeScript, Vite, TailwindCSS, Shadcn UI
- **Backend**: Express.js + Node.js
- **Database**: Firebase Firestore (client-side operations)
- **AI**: Google Gemini API (via backend proxy)
- **File Storage**: Cloudinary (signature generation via backend)
- **Real-time**: Firebase Firestore real-time listeners

### Architecture Pattern
- **Frontend-heavy**: Most business logic and data operations happen client-side
- **Backend role**: API proxies for external services (Gemini AI, Cloudinary)
- **Real-time data**: Direct Firebase Firestore integration using React hooks with live listeners
- **No REST CRUD**: All Firestore CRUD operations handled client-side for real-time updates

## Recent Changes (October 4, 2025)

### Backend Integration Completed
1. **Firebase Integration**
   - Client-side Firestore SDK initialized in `client/src/lib/firebase.ts`
   - Custom hooks for real-time data: `useComplaints`, `useChatSessions`, `useEducationalContent`
   - All CRUD operations happen client-side via Firestore SDK

2. **Backend API Endpoints**
   - `/api/ai/chat` - Gemini AI chatbot proxy with conversation context
   - `/api/cloudinary/signature` - Cloudinary upload signature generation
   - Firestore operations removed from backend (handled client-side)

3. **Bug Fixes**
   - Fixed React duplicate instance error caused by Cloudinary CDN script
   - Removed Firebase Admin SDK (not needed for client-side Firestore)
   - Simplified file upload to use native file input

## User Roles & Dashboards

### Student Dashboard
- File anonymous/named complaints with evidence attachments
- Real-time status tracking of complaints
- AI chatbot for cyber safety guidance
- Educational content library access
- Direct chat with faculty (anonymous option)

### Faculty Dashboard
- View and manage all student complaints
- Assign complaints to specific faculty
- Update complaint status (Pending → Investigating → Resolved → Closed)
- Real-time chat with students
- Create and publish educational content
- AI-assisted response suggestions

### Parent Dashboard
- Monitor child's complaints (read-only)
- View complaint status and faculty responses
- Access educational resources
- AI chatbot for parental guidance

## Key Features

### 1. Anonymous Reporting System
- Students can report incidents anonymously
- Complaints tracked by unique ID without revealing identity
- Optional identity reveal for serious cases

### 2. AI-Powered Assistance (Gemini)
- Context-aware chatbot for cyber safety advice
- Conversation history maintained
- Available in all three dashboards with role-specific responses

### 3. Real-time Communication
- Direct messaging between students and faculty
- Live status updates on complaints
- Firebase Firestore listeners for instant updates

### 4. Educational Content Management
- Faculty can create quizzes, articles, and resources
- Rich content with images and videos
- Categorized by topic (cyberbullying, fraud, privacy, etc.)

## Environment Variables
```
GEMINI_API_KEY - Google Gemini API key
VITE_FIREBASE_API_KEY - Firebase client config
VITE_FIREBASE_APP_ID - Firebase client config  
VITE_FIREBASE_PROJECT_ID - Firebase project ID
CLOUDINARY_CLOUD_NAME - Cloudinary config
CLOUDINARY_API_KEY - Cloudinary API key
CLOUDINARY_API_SECRET - Cloudinary secret
SESSION_SECRET - Express session secret
```

## File Structure

### Frontend (`client/src/`)
- `pages/` - Role-based dashboard pages
- `components/` - Reusable UI components
  - `AIChatWidget.tsx` - AI chatbot interface
  - `ComplaintForm.tsx` - Complaint submission form
  - `ComplaintCard.tsx` - Complaint display component
  - `ContentCard.tsx` - Educational content card
  - `StatusBadge.tsx` - Status indicator component
- `lib/firebase.ts` - Firebase configuration
- `hooks/useFirestore.ts` - Custom Firestore hooks

### Backend (`server/`)
- `routes.ts` - API endpoints (AI proxy, Cloudinary)
- `index.ts` - Express server setup

### Shared (`shared/`)
- `types.ts` - TypeScript interfaces for all data models

## Design System
- **Foundation**: Material Design principles
- **Typography**: Inter font family (300-700 weights)
- **Color Scheme**: 
  - Student: Purple accent (#9333EA)
  - Faculty: Orange accent (#F97316)
  - Parent: Teal accent (#14B8A6)
- **Dark Mode**: Full support with theme toggle
- **Components**: Shadcn UI + custom Material-inspired components

## Running the Application
```bash
npm run dev
```
- Backend: Express server on port 5000
- Frontend: Vite dev server (proxied through Express)
- Both servers run simultaneously via single command

## Data Models

### Complaint
```typescript
{
  id: string;
  studentId: string;
  type: 'cyberbullying' | 'online-fraud' | 'data-theft' | 'other';
  title: string;
  description: string;
  attachments: string[];
  status: 'pending' | 'investigating' | 'resolved' | 'closed';
  isAnonymous: boolean;
  assignedTo?: string;
  createdAt: Date;
  updatedAt: Date;
}
```

### Chat Session
```typescript
{
  id: string;
  studentId: string;
  facultyId?: string;
  isAnonymous: boolean;
  status: 'active' | 'closed';
  createdAt: Date;
  updatedAt: Date;
}
```

### Educational Content
```typescript
{
  id: string;
  title: string;
  type: 'article' | 'video' | 'quiz';
  category: string;
  content: string;
  createdBy: string;
  createdAt: Date;
}
```

## Known Limitations
1. File uploads use local object URLs (Cloudinary integration simplified)
2. Authentication not implemented (role switching via UI)
3. Parent-child relationship not enforced (demo purposes)

## Next Steps / Future Enhancements
1. Implement proper authentication (Firebase Auth)
2. Add parent-student account linking
3. Complete Cloudinary upload integration
4. Add email notifications for status updates
5. Implement complaint analytics dashboard
6. Add multi-language support
