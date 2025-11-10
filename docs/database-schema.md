# LumToDo Database Schema Design

**Project:** LumToDo - Gen-Z Todo List Application
**Database:** Supabase (PostgreSQL)
**Created:** 2025-11-10
**Architect:** Winston

---

## Schema Overview

This database schema supports a modern, role-based todo application with drag-and-drop sticky notes, gamification (coins), and premium theme store.

### Key Design Principles

1. **User-Centric**: All data ties back to authenticated users
2. **Flexible Organization**: Groups (sections) allow customizable workspaces
3. **Gamification Ready**: Coin system and theme purchases built-in
4. **Performance**: Indexed for common queries (user tasks, group tasks)
5. **Scalability**: Can grow to millions of tasks and users
6. **Data Integrity**: Foreign keys with cascade deletes

---

## Tables

### 1. `users` (Extended from Supabase Auth)

Extends Supabase's built-in auth.users with app-specific data.

```sql
CREATE TABLE public.users (
  id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  email TEXT UNIQUE NOT NULL,
  persona TEXT NOT NULL DEFAULT 'student' CHECK (persona IN ('student', 'hustler', 'wellness', 'creative', 'fitness')),
  coins INTEGER NOT NULL DEFAULT 0 CHECK (coins >= 0),
  selected_theme_id UUID REFERENCES themes(id),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_users_persona ON public.users(persona);
CREATE INDEX idx_users_email ON public.users(email);
```

**Fields:**
- `id`: Links to Supabase auth.users
- `email`: User's email (denormalized for convenience)
- `persona`: Selected role (student/hustler/wellness/creative/fitness)
- `coins`: Gamification currency earned from completing tasks
- `selected_theme_id`: Currently active theme
- `created_at`, `updated_at`: Timestamps

---

### 2. `groups` (Sections/Columns for Sticky Notes)

Containers that organize tasks. Users can create custom groups.

```sql
CREATE TABLE public.groups (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES public.users(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  color TEXT NOT NULL DEFAULT '#6366f1',
  icon TEXT,
  position INTEGER NOT NULL DEFAULT 0,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  
  CONSTRAINT unique_user_group_name UNIQUE(user_id, name)
);

CREATE INDEX idx_groups_user_id ON public.groups(user_id);
CREATE INDEX idx_groups_position ON public.groups(user_id, position);
```

**Fields:**
- `id`: Unique group identifier
- `user_id`: Owner of this group
- `name`: Display name (e.g., "Classes", "Projects", "Personal")
- `color`: Hex color for visual distinction
- `icon`: Optional emoji or icon identifier
- `position`: Sort order (for drag-reorder of groups themselves)
- `created_at`, `updated_at`: Timestamps

**Default Groups by Persona:**
- Student: "Classes", "Assignments", "Social", "Personal"
- Hustler: "Projects", "Client Work", "Content", "Admin"
- Wellness: "Self-Care", "Goals", "Habits", "Reflection"
- Creative: "Ideas", "In Progress", "Inspiration", "Completed"
- Fitness: "Workouts", "Nutrition", "Goals", "Progress"

---

### 3. `tasks` (Sticky Notes)

Individual todo items that belong to groups.

```sql
CREATE TABLE public.tasks (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES public.users(id) ON DELETE CASCADE,
  group_id UUID NOT NULL REFERENCES public.groups(id) ON DELETE CASCADE,
  title TEXT NOT NULL,
  description TEXT,
  completed BOOLEAN NOT NULL DEFAULT FALSE,
  due_date TIMESTAMPTZ,
  priority TEXT CHECK (priority IN ('low', 'medium', 'high')),
  position INTEGER NOT NULL DEFAULT 0,
  color TEXT DEFAULT '#fef3c7',
  coins_earned INTEGER NOT NULL DEFAULT 0,
  completed_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_tasks_user_id ON public.tasks(user_id);
CREATE INDEX idx_tasks_group_id ON public.tasks(group_id);
CREATE INDEX idx_tasks_completed ON public.tasks(completed);
CREATE INDEX idx_tasks_position ON public.tasks(group_id, position);
CREATE INDEX idx_tasks_due_date ON public.tasks(due_date) WHERE due_date IS NOT NULL;
```

**Fields:**
- `id`: Unique task identifier
- `user_id`: Task owner
- `group_id`: Which group/section this task belongs to
- `title`: Task content (required)
- `description`: Optional additional details
- `completed`: Task completion status
- `due_date`: Optional deadline
- `priority`: Visual priority indicator
- `position`: Sort order within the group (for drag-reorder)
- `color`: Sticky note color
- `coins_earned`: Coins awarded when completed (usually 10)
- `completed_at`: Timestamp of completion
- `created_at`, `updated_at`: Timestamps

---

### 4. `themes`

Visual themes (stock + premium) that users can apply.

```sql
CREATE TABLE public.themes (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT UNIQUE NOT NULL,
  description TEXT,
  is_premium BOOLEAN NOT NULL DEFAULT FALSE,
  coin_price INTEGER NOT NULL DEFAULT 0 CHECK (coin_price >= 0),
  money_price_cents INTEGER CHECK (money_price_cents >= 0),
  preview_image_url TEXT,
  css_variables JSONB NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_themes_premium ON public.themes(is_premium);
CREATE INDEX idx_themes_name ON public.themes(name);
```

**Fields:**
- `id`: Unique theme identifier
- `name`: Theme name (e.g., "Cyberpunk Neon", "Pastel Dream")
- `description`: Marketing description
- `is_premium`: TRUE for paid themes, FALSE for stock
- `coin_price`: Cost in coins (0 for stock themes)
- `money_price_cents`: Cost in real money (NULL if coin-only)
- `preview_image_url`: Thumbnail for store
- `css_variables`: JSON object with CSS custom properties
  ```json
  {
    "--bg-primary": "#1a1a2e",
    "--text-primary": "#eee",
    "--accent": "#ff00ff",
    "--glass-opacity": "0.1"
  }
  ```
- `created_at`: Timestamp

**Default Stock Themes:**
1. "Dark Cyberpunk" (default for student/hustler)
2. "Wellness Green" (default for wellness)
3. "Creative Gradient" (default for creative)
4. "Fitness Energy" (default for fitness)

---

### 5. `user_themes`

Junction table tracking which premium themes users own.

```sql
CREATE TABLE public.user_themes (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES public.users(id) ON DELETE CASCADE,
  theme_id UUID NOT NULL REFERENCES public.themes(id) ON DELETE CASCADE,
  purchased_with TEXT NOT NULL CHECK (purchased_with IN ('coins', 'money')),
  amount_paid INTEGER NOT NULL,
  purchased_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  
  CONSTRAINT unique_user_theme UNIQUE(user_id, theme_id)
);

CREATE INDEX idx_user_themes_user_id ON public.user_themes(user_id);
CREATE INDEX idx_user_themes_theme_id ON public.user_themes(theme_id);
```

**Fields:**
- `id`: Unique purchase record
- `user_id`: Buyer
- `theme_id`: Purchased theme
- `purchased_with`: Payment method ('coins' or 'money')
- `amount_paid`: Amount paid (in coins or cents)
- `purchased_at`: Purchase timestamp

---

### 6. `user_settings`

User preferences and app configuration.

```sql
CREATE TABLE public.user_settings (
  user_id UUID PRIMARY KEY REFERENCES public.users(id) ON DELETE CASCADE,
  show_completed_tasks BOOLEAN NOT NULL DEFAULT TRUE,
  default_task_color TEXT NOT NULL DEFAULT '#fef3c7',
  enable_animations BOOLEAN NOT NULL DEFAULT TRUE,
  enable_sound_effects BOOLEAN NOT NULL DEFAULT FALSE,
  date_format TEXT NOT NULL DEFAULT 'MM/DD/YYYY',
  coins_per_task INTEGER NOT NULL DEFAULT 10 CHECK (coins_per_task >= 0),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

**Fields:**
- `user_id`: Links to users table
- `show_completed_tasks`: Toggle completed task visibility
- `default_task_color`: Default sticky note color
- `enable_animations`: Performance toggle
- `enable_sound_effects`: Audio feedback toggle
- `date_format`: User's preferred date format
- `coins_per_task`: How many coins earned per task completion
- `created_at`, `updated_at`: Timestamps

---

## Row Level Security (RLS) Policies

Supabase uses PostgreSQL RLS for security. Each table needs policies.

### Users Table

```sql
-- Enable RLS
ALTER TABLE public.users ENABLE ROW LEVEL SECURITY;

-- Users can read their own data
CREATE POLICY "Users can view own profile"
  ON public.users FOR SELECT
  USING (auth.uid() = id);

-- Users can update their own data
CREATE POLICY "Users can update own profile"
  ON public.users FOR UPDATE
  USING (auth.uid() = id);

-- Users are automatically inserted on signup (handled by trigger)
CREATE POLICY "Users can insert own profile"
  ON public.users FOR INSERT
  WITH CHECK (auth.uid() = id);
```

### Groups Table

```sql
ALTER TABLE public.groups ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view own groups"
  ON public.groups FOR SELECT
  USING (auth.uid() = user_id);

CREATE POLICY "Users can create own groups"
  ON public.groups FOR INSERT
  WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can update own groups"
  ON public.groups FOR UPDATE
  USING (auth.uid() = user_id);

CREATE POLICY "Users can delete own groups"
  ON public.groups FOR DELETE
  USING (auth.uid() = user_id);
```

### Tasks Table

```sql
ALTER TABLE public.tasks ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view own tasks"
  ON public.tasks FOR SELECT
  USING (auth.uid() = user_id);

CREATE POLICY "Users can create own tasks"
  ON public.tasks FOR INSERT
  WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can update own tasks"
  ON public.tasks FOR UPDATE
  USING (auth.uid() = user_id);

CREATE POLICY "Users can delete own tasks"
  ON public.tasks FOR DELETE
  USING (auth.uid() = user_id);
```

### Themes Table

```sql
ALTER TABLE public.themes ENABLE ROW LEVEL SECURITY;

-- Everyone can read themes (for browsing store)
CREATE POLICY "Anyone can view themes"
  ON public.themes FOR SELECT
  TO authenticated
  USING (true);
```

### User_Themes Table

```sql
ALTER TABLE public.user_themes ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view own purchases"
  ON public.user_themes FOR SELECT
  USING (auth.uid() = user_id);

CREATE POLICY "Users can insert own purchases"
  ON public.user_themes FOR INSERT
  WITH CHECK (auth.uid() = user_id);
```

### User_Settings Table

```sql
ALTER TABLE public.user_settings ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view own settings"
  ON public.user_settings FOR SELECT
  USING (auth.uid() = user_id);

CREATE POLICY "Users can update own settings"
  ON public.user_settings FOR UPDATE
  USING (auth.uid() = user_id);

CREATE POLICY "Users can insert own settings"
  ON public.user_settings FOR INSERT
  WITH CHECK (auth.uid() = user_id);
```

---

## Database Functions & Triggers

### 1. Auto-Update Timestamp Function

```sql
CREATE OR REPLACE FUNCTION public.update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

### 2. Apply Triggers to Tables

```sql
CREATE TRIGGER update_users_updated_at BEFORE UPDATE ON public.users
  FOR EACH ROW EXECUTE FUNCTION public.update_updated_at_column();

CREATE TRIGGER update_groups_updated_at BEFORE UPDATE ON public.groups
  FOR EACH ROW EXECUTE FUNCTION public.update_updated_at_column();

CREATE TRIGGER update_tasks_updated_at BEFORE UPDATE ON public.tasks
  FOR EACH ROW EXECUTE FUNCTION public.update_updated_at_column();

CREATE TRIGGER update_user_settings_updated_at BEFORE UPDATE ON public.user_settings
  FOR EACH ROW EXECUTE FUNCTION public.update_updated_at_column();
```

### 3. Create User Profile on Signup

```sql
CREATE OR REPLACE FUNCTION public.handle_new_user()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO public.users (id, email)
  VALUES (NEW.id, NEW.email);
  
  INSERT INTO public.user_settings (user_id)
  VALUES (NEW.id);
  
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

CREATE TRIGGER on_auth_user_created
  AFTER INSERT ON auth.users
  FOR EACH ROW EXECUTE FUNCTION public.handle_new_user();
```

### 4. Award Coins on Task Completion

```sql
CREATE OR REPLACE FUNCTION public.award_coins_on_completion()
RETURNS TRIGGER AS $$
BEGIN
  -- Only award coins if task is being marked complete (not already complete)
  IF NEW.completed = TRUE AND (OLD.completed = FALSE OR OLD.completed IS NULL) THEN
    -- Get coins_per_task from user settings
    UPDATE public.users
    SET coins = coins + (
      SELECT coins_per_task FROM public.user_settings WHERE user_id = NEW.user_id
    )
    WHERE id = NEW.user_id;
    
    -- Record coins earned on task
    NEW.coins_earned = (SELECT coins_per_task FROM public.user_settings WHERE user_id = NEW.user_id);
    NEW.completed_at = NOW();
  END IF;
  
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER award_coins_trigger
  BEFORE UPDATE ON public.tasks
  FOR EACH ROW EXECUTE FUNCTION public.award_coins_on_completion();
```

### 5. Create Default Groups for New Users

```sql
CREATE OR REPLACE FUNCTION public.create_default_groups()
RETURNS TRIGGER AS $$
DECLARE
  persona_groups TEXT[][];
BEGIN
  -- Define default groups based on persona
  CASE NEW.persona
    WHEN 'student' THEN
      persona_groups := ARRAY[
        ['Classes', '#3b82f6', '📚'],
        ['Assignments', '#ef4444', '📝'],
        ['Social', '#10b981', '🎉'],
        ['Personal', '#8b5cf6', '✨']
      ];
    WHEN 'hustler' THEN
      persona_groups := ARRAY[
        ['Projects', '#f59e0b', '💼'],
        ['Client Work', '#06b6d4', '👔'],
        ['Content', '#ec4899', '📱'],
        ['Admin', '#6366f1', '⚙️']
      ];
    WHEN 'wellness' THEN
      persona_groups := ARRAY[
        ['Self-Care', '#10b981', '🧘'],
        ['Goals', '#3b82f6', '🎯'],
        ['Habits', '#8b5cf6', '✅'],
        ['Reflection', '#f59e0b', '💭']
      ];
    WHEN 'creative' THEN
      persona_groups := ARRAY[
        ['Ideas', '#f59e0b', '💡'],
        ['In Progress', '#3b82f6', '🎨'],
        ['Inspiration', '#ec4899', '✨'],
        ['Completed', '#10b981', '🏆']
      ];
    WHEN 'fitness' THEN
      persona_groups := ARRAY[
        ['Workouts', '#ef4444', '💪'],
        ['Nutrition', '#10b981', '🥗'],
        ['Goals', '#3b82f6', '🎯'],
        ['Progress', '#f59e0b', '📈']
      ];
  END CASE;
  
  -- Insert default groups
  FOR i IN 1..array_length(persona_groups, 1) LOOP
    INSERT INTO public.groups (user_id, name, color, icon, position)
    VALUES (NEW.id, persona_groups[i][1], persona_groups[i][2], persona_groups[i][3], i - 1);
  END LOOP;
  
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

CREATE TRIGGER create_default_groups_trigger
  AFTER INSERT ON public.users
  FOR EACH ROW EXECUTE FUNCTION public.create_default_groups();
