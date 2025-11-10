# LumToDo - Technical Architecture

**Project:** LumToDo - Production-Ready Gen-Z Todo List Application
**Tech Stack:** Vanilla HTML, CSS, JavaScript + Supabase
**Architecture Type:** Single Page Application (SPA)
**Target Audience:** Gen-Z users (ages 18-26)
**Architect:** Winston
**Date:** 2025-11-10

---

## Executive Summary

LumToDo is a modern, gesture-driven todo application built with vanilla web technologies (no frameworks) that features role-based personalization, drag-and-drop sticky notes, gamification through coin rewards, and a premium theme store. The application uses Supabase for backend services (authentication, database, real-time sync).

### Key Differentiators

1. **Role-Based Personas** - 5 user types with custom themes and default workflows
2. **Gesture-First Interface** - Mobile-optimized touch interactions
3. **Gamification** - Coin rewards for task completion
4. **Premium Themes** - Monetization through design store
5. **Zero Framework** - Pure HTML/CSS/JS for maximum performance

---

## System Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                        Browser (Client)                      │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │   index.html │  │  styles.css  │  │    app.js        │  │
│  │             │  │              │  │                  │  │
│  │  - Layout   │  │  - Themes    │  │  - State Mgmt   │  │
│  │  - Structure│  │  - Animations│  │  - Supabase     │  │
│  │  - Templates│  │  - Responsive│  │  - UI Logic     │  │
│  └─────────────┘  └──────────────┘  └──────────────────┘  │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐  │
│  │           JavaScript Modules (ES6)                    │  │
│  ├──────────────────────────────────────────────────────┤  │
│  │  auth.js  │  tasks.js  │  groups.js │  themes.js   │  │
│  │  ui.js    │  gestures.js │  sync.js │  store.js    │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                            ↕ HTTPS
┌─────────────────────────────────────────────────────────────┐
│                    Supabase Backend                          │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │   Auth      │  │  PostgreSQL  │  │   Realtime       │  │
│  │             │  │              │  │                  │  │
│  │  - Signup   │  │  - 6 Tables  │  │  - Live Sync    │  │
│  │  - Login    │  │  - RLS       │  │  - Websockets   │  │
│  │  - Sessions │  │  - Triggers  │  │  - Presence     │  │
│  └─────────────┘  └──────────────┘  └──────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

---

## Technology Stack

### Frontend

| Technology | Purpose | Version |
|------------|---------|---------|
| **HTML5** | Structure & semantic markup | - |
| **CSS3** | Styling, animations, theming | - |
| **JavaScript (ES6+)** | Application logic, interactivity | ES2020+ |
| **Supabase JS Client** | Backend SDK | 2.x |

### Backend (Supabase)

| Service | Purpose |
|---------|---------|
| **PostgreSQL 17** | Primary database |
| **Supabase Auth** | User authentication |
| **Row Level Security** | Data access control |
| **Database Functions** | Business logic automation |
| **Realtime** | Live data synchronization |

### Development Tools

- **VS Code** - IDE
- **Live Server** - Local development server
- **Chrome DevTools** - Debugging & performance
- **Git** - Version control

---

## Project Structure

```
LumToDo/
├── index.html                 # Main HTML file
├── README.md                  # Project documentation
│
├── css/
│   ├── reset.css             # CSS reset/normalize
│   ├── variables.css         # CSS custom properties
│   ├── base.css              # Base styles & typography
│   ├── layout.css            # Grid & flexbox layouts
│   ├── components/
│   │   ├── sticky-note.css   # Sticky note component
│   │   ├── group.css         # Group/section component
│   │   ├── modal.css         # Modal dialogs
│   │   ├── store.css         # Theme store UI
│   │   └── auth.css          # Login/signup forms
│   ├── animations.css        # Animation definitions
│   └── themes.css            # Theme-specific styles
│
├── js/
│   ├── config.js             # Supabase config & constants
│   ├── app.js                # Main application entry point
│   ├── modules/
│   │   ├── auth.js           # Authentication logic
│   │   ├── state.js          # Global state management
│   │   ├── tasks.js          # Task CRUD operations
│   │   ├── groups.js         # Group management
│   │   ├── themes.js         # Theme system
│   │   ├── store.js          # Theme store logic
│   │   ├── gestures.js       # Touch gesture handlers
│   │   ├── drag-drop.js      # Drag & drop system
│   │   ├── sync.js           # Real-time sync logic
│   │   ├── ui.js             # UI rendering & updates
│   │   ├── animations.js     # Animation controller
│   │   └── utils.js          # Helper functions
│   └── workers/
│       └── sync-worker.js    # Background sync (optional)
│
├── assets/
│   ├── icons/                # SVG icons
│   ├── images/               # Images & theme previews
│   └── fonts/                # Custom fonts (if any)
│
└── docs/
    ├── brainstorming-session-results.md
    ├── database-schema.md
    ├── database-implementation-guide.md
    ├── supabase-setup-complete.md
    └── architecture.md        # This file
```

---

## Component Architecture

### 1. Authentication System ([`js/modules/auth.js`](js/modules/auth.js))

**Responsibilities:**
- User signup with persona selection
- Login/logout
- Session management
- Password reset

**Key Functions:**
```javascript
async function signUp(email, password, persona)
async function login(email, password)
async function logout()
async function getCurrentUser()
async function onAuthStateChange(callback)
```

**Flow:**
```
User visits → Check session → 
  ├─ Logged in → Load app
  └─ Not logged in → Show auth UI
       ├─ Signup → Select persona → Create account → Load app
       └─ Login → Authenticate → Load app
```

---

### 2. State Management ([`js/modules/state.js`](js/modules/state.js))

**Global State Object:**
```javascript
const state = {
  user: {
    id: null,
    email: null,
    persona: null,
    coins: 0,
    selectedTheme: null
  },
  groups: [],
  tasks: {},  // Keyed by group_id
  themes: [],
  settings: {},
  ui: {
    activeGroup: null,
    draggedTask: null,
    isStoreOpen: false
  }
}
```

**State Management Pattern:**
- Single source of truth
- Immutable updates
- UI auto-updates on state change
- LocalStorage for offline persistence

**Key Functions:**
```javascript
function setState(path, value)
function getState(path)
function subscribe(path, callback)
```

---

### 3. Task Management ([`js/modules/tasks.js`](js/modules/tasks.js))

**Responsibilities:**
- Create, read, update, delete tasks
- Task completion (triggers coin reward)
- Move tasks between groups
- Reorder tasks within groups

**Key Functions:**
```javascript
async function createTask(groupId, title, options)
async function updateTask(taskId, updates)
async function deleteTask(taskId)
async function completeTask(taskId)
async function moveTask(taskId, toGroupId, newPosition)
async function fetchTasksByGroup(groupId)
```

**Task Object Structure:**
```javascript
{
  id: 'uuid',
  user_id: 'uuid',
  group_id: 'uuid',
  title: 'Complete project',
  description: null,
  completed: false,
  due_date: null,
  priority: 'medium',
  position: 0,
  color: '#fef3c7',
  coins_earned: 0,
  completed_at: null,
  created_at: '2025-11-10T...',
  updated_at: '2025-11-10T...'
}
```

---

### 4. Group Management ([`js/modules/groups.js`](js/modules/groups.js))

**Responsibilities:**
- Fetch user's groups
- Create custom groups
- Update group properties (name, color, icon)
- Reorder groups
- Delete groups (cascade deletes tasks)

**Key Functions:**
```javascript
async function fetchGroups()
async function createGroup(name, color, icon)
async function updateGroup(groupId, updates)
async function deleteGroup(groupId)
async function reorderGroups(groupIds)
```

**Default Groups by Persona:**
- Student: Classes, Assignments, Social, Personal
- Hustler: Projects, Client Work, Content, Admin
- Wellness: Self-Care, Goals, Habits, Reflection
- Creative: Ideas, In Progress, Inspiration, Completed
- Fitness: Workouts, Nutrition, Goals, Progress

---

### 5. Theme System ([`js/modules/themes.js`](js/modules/themes.js))

**Responsibilities:**
- Load available themes
- Apply theme (inject CSS variables)
- Save theme preference
- Check theme ownership (for premium)

**Key Functions:**
```javascript
async function fetchThemes()
async function applyTheme(themeId)
async function hasTheme(themeId)
function injectThemeCSS(cssVariables)
```

**CSS Custom Properties:**
```css
:root {
  --bg-primary: #1a1a2e;
  --bg-secondary: #16213e;
  --bg-tertiary: #0f3460;
  --text-primary: #eaeaea;
  --text-secondary: #a0a0a0;
  --accent-primary: #ff00ff;
  --accent-secondary: #00ffff;
  --glass-bg: rgba(255, 255, 255, 0.05);
  --glass-border: rgba(255, 255, 255, 0.1);
}
```

---

### 6. Theme Store ([`js/modules/store.js`](js/modules/store.js))

**Responsibilities:**
- Display available themes
- Handle theme purchases (coins or money)
- Validate user has enough coins
- Record purchases in database

**Key Functions:**
```javascript
async function openStore()
async function purchaseWithCoins(themeId)
async function purchaseWithMoney(themeId)
async function getUserPurchasedThemes()
```

**Purchase Flow:**
```
User clicks theme → Check ownership →
  ├─ Owned → Apply theme
  └─ Not owned → Show purchase options
       ├─ Coins → Check balance → Deduct coins → Record purchase → Apply
       └─ Money → Payment gateway → Record purchase → Apply
```

---

### 7. Gesture System ([`js/modules/gestures.js`](js/modules/gestures.js))

**Supported Gestures:**

1. **Swipe Right** - Mark task complete
2. **Swipe Left** - Delete/archive task
3. **Double Tap** - Enter edit mode
4. **Pinch Zoom** - Expand/collapse group
5. **Long Press + Drag** - Drag & drop reorder

**Implementation:**
```javascript
function initGestures(element) {
  let touchStart = null
  let touchEnd = null
  let tapCount = 0
  let longPressTimer = null
  
  element.addEventListener('touchstart', handleTouchStart)
  element.addEventListener('touchmove', handleTouchMove)
  element.addEventListener('touchend', handleTouchEnd)
}
```

**Desktop Mouse Equivalents:**
- Swipe → Click buttons
- Double tap → Double click
- Pinch → Scroll wheel
- Long press + drag → Click + drag

---

### 8. Drag & Drop System ([`js/modules/drag-drop.js`](js/modules/drag-drop.js))

**Responsibilities:**
- Handle sticky note dragging (touch & mouse)
- Visual feedback during drag
- Drop zone highlighting
- Update task position/group in database

**Implementation:**
```javascript
class DragDropManager {
  constructor() {
    this.draggedElement = null
    this.draggedData = null
    this.dropZones = []
  }
  
  initDraggable(element, data) {
    element.draggable = true
    element.addEventListener('dragstart', (e) => this.onDragStart(e, data))
    element.addEventListener('dragend', (e) => this.onDragEnd(e))
  }
  
  initDropZone(element, groupId) {
    element.addEventListener('dragover', (e) => this.onDragOver(e))
    element.addEventListener('drop', (e) => this.onDrop(e, groupId))
  }
}
```

---

### 9. Real-time Sync ([`js/modules/sync.js`](js/modules/sync.js))

**Responsibilities:**
- Subscribe to database changes
- Update UI when data changes remotely
- Handle conflicts (last-write-wins)
- Offline queue (optional)

**Supabase Realtime:**
```javascript
async function initRealtimeSync() {
  // Subscribe to tasks changes
  supabase
    .channel('tasks-changes')
    .on('postgres_changes', 