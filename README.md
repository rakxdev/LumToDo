# 🎯 LumToDo

**A Modern, Gamified Todo List Application for Gen-Z**

![LumToDo Logo](assets/logo.svg)

---

## ✨ Features

- 🎭 **5 Role-Based Personas** - Student, Side Hustler, Wellness, Creative, Fitness
- 📝 **Drag & Drop Sticky Notes** - Organize tasks visually across sections
- 👆 **Gesture Controls** - Swipe, double-tap, pinch, long-press (mobile-optimized)
- 🪙 **Gamification** - Earn coins for completing tasks
- 🎨 **Premium Theme Store** - 4 free themes + 2 premium themes
- 🌙 **Dark Mode** - Cyberpunk-inspired with glassmorphism
- ⚡ **Real-time Sync** - Multi-device support via Supabase
- 🎬 **Smooth Animations** - 60 FPS, subtle and purposeful
- 📱 **Fully Responsive** - Mobile-first design

---

## 🚀 Tech Stack

- **Frontend:** Vanilla HTML, CSS, JavaScript (ES6+)
- **Backend:** Supabase (PostgreSQL, Auth, Realtime)
- **Hosting:** Static hosting (Netlify/Vercel recommended)
- **No Frameworks:** Pure web technologies for maximum performance

---

## 📁 Project Structure

```
LumToDo/
├── index.html              # Main application
├── assets/
│   ├── logo.svg           # App logo
│   ├── favicon.svg        # Favicon
│   ├── icons/             # UI icons
│   └── images/            # Theme previews, etc.
├── css/
│   ├── reset.css          # CSS reset
│   ├── variables.css      # CSS custom properties
│   ├── base.css           # Base styles
│   ├── layout.css         # Layout system
│   ├── themes.css         # Theme definitions
│   ├── animations.css     # Animation library
│   └── components/        # Component styles
│       ├── auth.css
│       ├── sticky-note.css
│       ├── group.css
│       ├── modal.css
│       └── store.css
├── js/
│   ├── config.js          # Supabase configuration
│   ├── app.js             # Main entry point
│   └── modules/           # JavaScript modules
│       ├── auth.js
│       ├── state.js
│       ├── tasks.js
│       ├── groups.js
│       ├── themes.js
│       ├── store.js
│       ├── gestures.js
│       ├── drag-drop.js
│       ├── sync.js
│       ├── ui.js
│       ├── animations.js
│       └── utils.js
└── docs/                  # Documentation
    ├── brainstorming-session-results.md
    ├── database-schema.md
    ├── database-implementation-guide.md
    ├── supabase-setup-complete.md
    ├── architecture.md
    └── animation-choreography.md
```

---

## 🛠️ Setup Instructions

### Prerequisites

- Modern web browser (Chrome, Firefox, Safari, Edge)
- Text editor (VS Code recommended)
- Live Server extension (for local development)

### 1. Clone Repository

```bash
git clone <repository-url>
cd LumToDo
```

### 2. Configure Supabase

Open `js/config.js` and update with your Supabase credentials:

```javascript
const SUPABASE_URL = "your-project-url"
const SUPABASE_ANON_KEY = "your-anon-key"
```

**Note:** Database is already set up. See [`docs/supabase-setup-complete.md`](docs/supabase-setup-complete.md) for details.

### 3. Run Locally

Open `index.html` with Live Server or any static server:

```bash
# Using VS Code Live Server
# Right-click index.html → "Open with Live Server"

# Or use Python
python -m http.server 8000

# Or use Node.js
npx serve
```

Visit `http://localhost:8000` (or your server's port).

---

## 📖 User Guide

### First Time Setup

1. **Sign Up** - Create account with email/password
2. **Choose Persona** - Select your role (Student, Hustler, etc.)
3. **Default Groups Created** - 4 sections based on your persona
4. **Start Adding Tasks** - Create sticky notes in any section

### Using the App

#### Adding Tasks
- Click "+ New Task" button or tap a section
- Type your task and press Enter
- Task appears as a sticky note

#### Completing Tasks
- **Desktop:** Click checkbox
- **Mobile:** Swipe right on task
- Earns you 10 coins! 🪙

#### Organizing Tasks
- **Drag & Drop:** Long-press and drag to move between sections
- **Reorder:** Drag up/down within a section

#### Gesture Controls (Mobile)

| Gesture | Action |
|---------|--------|
| Swipe Right | Complete task |
| Swipe Left | Delete task |
| Double Tap | Edit task |
| Pinch Zoom | Expand/collapse section |
| Long Press + Drag | Move task |

#### Themes & Customization
- Click theme icon (top-right)
- Browse 4 free + 2 premium themes
- Premium themes: 500-750 coins or $2.99-$4.99
- Changes apply instantly

---

## 🎨 Themes

### Free Themes
1. **Dark Cyberpunk** - Default neon theme
2. **Wellness Green** - Calming green
3. **Creative Gradient** - Vibrant gradients
4. **Fitness Energy** - High-energy red

### Premium Themes
5. **Midnight Blue** - Deep blue + gold (500 coins / $2.99)
6. **Neon Dreams** - Ultra-vibrant neon (750 coins / $4.99)

---

## 🏗️ Architecture

LumToDo uses a **modular architecture** with separation of concerns:

- **State Management** - Single source of truth in `state.js`
- **UI Rendering** - React-like rendering in `ui.js`
- **Real-time Sync** - Supabase subscriptions in `sync.js`
- **Gesture System** - Touch event handling in `gestures.js`

See [`docs/architecture.md`](docs/architecture.md) for details.

---

## 🗄️ Database

6 PostgreSQL tables via Supabase:
- `users` - User profiles, persona, coins
- `groups` - Task sections/columns
- `tasks` - Todo items (sticky notes)
- `themes` - Visual themes (stock + premium)
- `user_themes` - Theme purchases
- `user_settings` - User preferences

**Features:**
- Row Level Security (RLS) enabled
- Auto-award coins on task completion
- Default groups created per persona
- Real-time sync across devices

See [`docs/database-schema.md`](docs/database-schema.md) for complete schema.

---

## 🎬 Animations

All animations are **subtle, smooth, and purposeful**:
- 60 FPS performance target
- GPU-accelerated (transforms + opacity)
- Duration: 150-500ms
- Easing: expo, back, smooth

See [`docs/animation-choreography.md`](docs/animation-choreography.md) for full catalog.

---

## 🧪 Testing

### Manual Testing Checklist
- [ ] Signup/login flow
- [ ] Create/complete/delete tasks
- [ ] Drag & drop (desktop + mobile)
- [ ] All 5 gesture controls
- [ ] Theme switching
- [ ] Theme store purchases
- [ ] Real-time sync (two devices)
- [ ] Responsive design (320px - 1920px)
- [ ] Browser compatibility

---

## 🚢 Deployment

### Netlify (Recommended)

1. Push to GitHub
2. Connect repository to Netlify
3. Build settings: None (static site)
4. Deploy!

### Vercel

1. `npm install -g vercel`
2. `vercel`
3. Follow prompts

### Manual Deployment

Upload all files to any static hosting:
- Netlify Drop
- GitHub Pages
- Vercel
- Firebase Hosting
- AWS S3 + CloudFront

---

## 📊 Performance

- **First Contentful Paint:** < 1.5s
- **Time to Interactive:** < 3.5s
- **Lighthouse Score:** 95+
- **Animation FPS:** 60
- **Bundle Size:** ~50KB (gzipped)

---

## 🤝 Contributing

This is a personal project, but suggestions are welcome!

1. Fork repository
2. Create feature branch
3. Make changes
4. Test thoroughly
5. Submit pull request

---

## 📄 License

MIT License - Feel free to use for personal or commercial projects.

---

## 📬 Contact

- **Project:** LumToDo
- **Created:** 2025-11-10
- **Tech Stack:** Vanilla Web + Supabase

---

## 🙏 Acknowledgments

- **Supabase** - Backend infrastructure
- **BMad Method** - Project planning framework
- **Gen-Z Community** - Design inspiration

---

**Built with 💜 for productivity-minded Gen-Z**