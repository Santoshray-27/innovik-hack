# Design Guidelines: Student Cyber Safety Platform

## Design Approach: Material Design Foundation with Trust-Focused Customization

**Rationale**: This is a utility-focused safety platform requiring clarity, trust, and efficiency. Material Design provides the structured foundation needed for complex dashboards while allowing customization for the sensitive nature of cybersecurity education.

**Core Principles**:
- **Trust through clarity**: Clean, unambiguous interfaces that communicate safety
- **Role-based visual hierarchy**: Distinct but cohesive dashboards for Students, Faculty, and Parents
- **Privacy-first design**: Visual cues that reinforce anonymity and data protection
- **Accessible urgency**: Emergency features are visible but not anxiety-inducing

---

## Color Palette

### Light Mode
- **Primary (Trust Blue)**: 210 95% 42% - Used for primary actions, navigation, active states
- **Secondary (Safe Green)**: 158 64% 52% - Positive actions, resolved complaints, success states
- **Alert (Warm Amber)**: 38 92% 50% - In-progress items, warnings, attention needed
- **Danger (Calm Red)**: 0 70% 58% - Delete actions, urgent alerts (used sparingly)
- **Background**: 0 0% 98% - Main app background
- **Surface**: 0 0% 100% - Cards, panels, elevated surfaces
- **Text Primary**: 220 13% 18%
- **Text Secondary**: 220 9% 46%
- **Border**: 220 13% 91%

### Dark Mode
- **Primary**: 210 95% 65%
- **Secondary**: 158 64% 60%
- **Alert**: 38 92% 65%
- **Danger**: 0 70% 70%
- **Background**: 220 13% 10%
- **Surface**: 220 13% 15%
- **Text Primary**: 0 0% 98%
- **Text Secondary**: 220 9% 70%
- **Border**: 220 13% 25%

### Role-Specific Accent Colors
- **Student Dashboard Accent**: 270 75% 60% (Supportive Purple)
- **Faculty Dashboard Accent**: 24 90% 58% (Responsible Orange)
- **Parent Dashboard Accent**: 195 80% 55% (Protective Teal)

---

## Typography

**Font Stack**: Inter (primary), system-ui fallback via Google Fonts CDN

### Hierarchy
- **Dashboard Headers**: font-bold text-2xl md:text-3xl tracking-tight
- **Section Titles**: font-semibold text-xl md:text-2xl
- **Card Headers**: font-semibold text-lg
- **Body Text**: font-normal text-base leading-relaxed
- **Small Labels**: font-medium text-sm
- **Captions**: font-normal text-xs text-secondary
- **AI Chat**: font-normal text-base leading-7 (increased line height for readability)

---

## Layout System

**Spacing Primitives**: Tailwind units of 2, 4, 6, and 8 (p-2, h-8, m-6, gap-4, etc.)

### Dashboard Structure
- **Sidebar Navigation**: Fixed width of 64 (collapsed) or 256 (expanded)
- **Main Content Area**: max-w-7xl with px-4 md:px-6 lg:px-8
- **Card Spacing**: gap-4 for grids, gap-6 for vertical stacks
- **Section Padding**: py-6 md:py-8
- **Form Spacing**: space-y-4 for form groups

### Responsive Breakpoints
- Mobile: Single column, stacked cards, bottom navigation
- Tablet (md:): Two-column grids, visible sidebar toggle
- Desktop (lg:): Multi-column dashboards, persistent sidebar

---

## Component Library

### Navigation
- **Top Bar**: Sticky header with logo, role indicator, user menu, dark mode toggle, and emergency alert button (Student/Parent only)
- **Sidebar**: Collapsible navigation with icon + label, active state with accent color left border (4px)
- **Role Badge**: Small pill badge showing "Student", "Faculty", or "Parent" with role-specific accent color

### Cards & Surfaces
- **Dashboard Cards**: Rounded corners (rounded-xl), subtle shadow (shadow-sm), hover elevation (hover:shadow-md transition-shadow)
- **Complaint Cards**: Left border (border-l-4) color-coded by status - blue (new), amber (in progress), green (resolved)
- **Content Cards**: Compact design with thumbnail, title, description, completion checkbox
- **Chat Bubbles**: Rounded-2xl with different background colors for student vs faculty messages

### Forms & Inputs
- **Text Inputs**: Consistent border (border-2), rounded-lg, focus ring with primary color, dark mode compatible backgrounds
- **Textareas**: Minimum height h-32, resize-y
- **File Upload**: Drag-and-drop zone with dashed border, icon, and helper text
- **Select Dropdowns**: Custom styled with chevron icon
- **Checkboxes/Radio**: Custom styled with accent colors per role
- **Privacy Toggle**: Prominent toggle switch for "Anonymous Mode" with icon and clear label

### Buttons
- **Primary**: bg-primary text-white rounded-lg px-6 py-2.5 font-medium shadow-sm hover:opacity-90
- **Secondary**: border-2 border-primary text-primary rounded-lg px-6 py-2.5 font-medium hover:bg-primary/5
- **Danger**: bg-danger text-white rounded-lg px-4 py-2 font-medium
- **Icon Buttons**: Rounded-full p-2 hover:bg-surface
- **Emergency Button**: Prominent red button with pulse animation (animate-pulse, only when needed)

### AI Chatbot Widget
- **Floating Widget**: Fixed bottom-right, rounded-2xl shadow-xl, expandable from icon to full chat (w-80 h-96)
- **Chat Header**: Role-specific accent gradient, "AI Assistant" title with bot icon
- **Message Display**: Alternating backgrounds, timestamps, typing indicators
- **Input Area**: Sticky bottom with attachment button, text input, send button

### Data Display
- **Status Badges**: Inline pills with dot indicator - New (blue), In Progress (amber), Resolved (green)
- **Timeline View**: Vertical line with circular nodes for complaint progression
- **Statistics Cards**: Large number displays with trend indicators and icons
- **Faculty Availability**: Green dot for online, gray for offline, with last-seen timestamp

### Modals & Overlays
- **Modal Backdrop**: bg-black/50 backdrop-blur-sm
- **Modal Content**: Centered, max-w-2xl, rounded-2xl, shadow-2xl with proper padding
- **Quiz Modal**: Full-screen on mobile, max-w-3xl on desktop, progress bar at top
- **Confirmation Dialogs**: Compact modals with clear action buttons

### Notifications
- **Toast Notifications**: Slide in from top-right, auto-dismiss in 5s, color-coded by type
- **Inline Alerts**: Rounded-lg with icon, colored left border, dismissible
- **Complaint Update Banner**: Sticky notification for status changes

---

## Role-Specific Dashboard Layouts

### Student Dashboard
- **Hero Section**: Welcome message with name (if not anonymous), quick stats (complaints filed, lessons completed)
- **Quick Actions Row**: Large icon buttons for "Report Incident", "Chat with Faculty", "AI Help"
- **Main Grid**: 2-column on desktop (Complaints + Learning Hub), stacked on mobile
- **Floating Elements**: AI chatbot widget, active faculty sidebar

### Faculty Dashboard
- **Stats Overview**: 4-column grid showing pending complaints, active chats, content items, student engagement
- **Tabbed Interface**: Tabs for Complaints, Chats, Content Management, Analytics
- **Complaint Table**: Sortable, filterable table with status indicators and quick actions
- **Chat Panel**: Split view with session list (left) and active chat (right)

### Parent Dashboard
- **Resource Library**: Card grid for guidelines, organized by category (cyberbullying, fraud, data theft)
- **Emergency Kit**: Prominent accordion with step-by-step cards, contact numbers in large, readable format
- **AI Assistant Access**: Dedicated section with example questions and conversation starters

---

## Images

**No hero images required** - This is a utility dashboard application focused on functionality over marketing aesthetics.

**Functional Images**:
- **Educational Content**: Faculty-uploaded images/videos displayed in content cards with proper aspect ratio handling
- **Evidence Attachments**: Student-uploaded screenshots/photos in complaint cards, displayed as thumbnails with lightbox expansion
- **Avatar Placeholders**: Abstract geometric patterns or initials for anonymous users, profile photos for identified faculty
- **Illustration Assets**: Simple line illustrations for empty states ("No complaints yet", "No active chats")
- **Emergency Kit Icons**: Clear, recognizable icons for emergency actions (call, message, report)

---

## Animation Guidelines

**Minimal, purposeful animations only**:
- Smooth transitions for sidebar collapse/expand (transition-all duration-300)
- Card hover elevations (transition-shadow duration-200)
- Page transitions with fade (opacity transitions)
- Loading spinners for AI responses and data fetching
- NO scroll-based animations
- NO decorative motion graphics

---

## Accessibility & Safety Features

- Maintain consistent dark mode across all inputs, cards, and surfaces
- High contrast ratios for all text (WCAG AA minimum)
- Focus indicators on all interactive elements (ring-2 ring-primary)
- Emergency button always accessible with keyboard (fixed position, tab-accessible)
- Anonymous mode visually indicated with badge/icon throughout interface
- Screen reader friendly labels on all icon-only buttons
- Skip navigation links for keyboard users