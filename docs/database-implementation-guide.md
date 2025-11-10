# LumToDo Database Implementation Guide

**Project:** LumToDo - Gen-Z Todo List Application
**Database:** Supabase (PostgreSQL)
**Status:** Ready for Implementation

---

## Quick Start

1. Open your Supabase project: **LumToDo**
2. Go to SQL Editor
3. Copy and paste the Complete Migration Script below
4. Execute the script
5. Verify tables were created in the Table Editor

---

## Complete SQL Migration Script

Execute this entire script in Supabase SQL Editor:

```sql
-- ============================================================================
-- LumToDo Database Schema - Complete Migration Script
-- ============================================================================

-- 1. CREATE TABLES
-- ============================================================================

-- Users Table (extends Supabase auth.users)
CREATE TABLE public.users (
  id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  email TEXT UNIQUE NOT NULL,
  persona TEXT NOT NULL DEFAULT 'student' CHECK (persona IN ('student', 'hustler', 'wellness', 'creative', 'fitness')),
  coins INTEGER NOT NULL DEFAULT 0 CHECK (coins >= 0),
  selected_theme_id UUID,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_users_persona ON public.users(persona);
CREATE INDEX idx_users_email ON public.users(email);

-- Groups Table (sections for organizing tasks)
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

-- Tasks Table (sticky notes)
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

-- Themes Table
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

-- User Themes Junction Table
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

-- User Settings Table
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

-- Add foreign key for selected_theme_id after themes table exists
ALTER TABLE public.users ADD CONSTRAINT fk_users_selected_theme 
  FOREIGN KEY (selected_theme_id) REFERENCES public.themes(id) ON DELETE SET NULL;

-- 2. ROW LEVEL SECURITY POLICIES
-- ============================================================================

-- Enable RLS on all tables
ALTER TABLE public.users ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.groups ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.tasks ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.themes ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.user_themes ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.user_settings ENABLE ROW LEVEL SECURITY;

-- Users policies
CREATE POLICY "Users can view own profile" ON public.users
  FOR SELECT USING (auth.uid() = id);
CREATE POLICY "Users can update own profile" ON public.users
  FOR UPDATE USING (auth.uid() = id);
CREATE POLICY "Users can insert own profile" ON public.users
  FOR INSERT WITH CHECK (auth.uid() = id);

-- Groups policies
CREATE POLICY "Users can view own groups" ON public.groups
  FOR SELECT USING (auth.uid() = user_id);
CREATE POLICY "Users can create own groups" ON public.groups
  FOR INSERT WITH CHECK (auth.uid() = user_id);
CREATE POLICY "Users can update own groups" ON public.groups
  FOR UPDATE USING (auth.uid() = user_id);
CREATE POLICY "Users can delete own groups" ON public.groups
  FOR DELETE USING (auth.uid() = user_id);

-- Tasks policies
CREATE POLICY "Users can view own tasks" ON public.tasks
  FOR SELECT USING (auth.uid() = user_id);
CREATE POLICY "Users can create own tasks" ON public.tasks
  FOR INSERT WITH CHECK (auth.uid() = user_id);
CREATE POLICY "Users can update own tasks" ON public.tasks
  FOR UPDATE USING (auth.uid() = user_id);
CREATE POLICY "Users can delete own tasks" ON public.tasks
  FOR DELETE USING (auth.uid() = user_id);

-- Themes policies (everyone can view)
CREATE POLICY "Anyone can view themes" ON public.themes
  FOR SELECT TO authenticated USING (true);

-- User Themes policies
CREATE POLICY "Users can view own purchases" ON public.user_themes
  FOR SELECT USING (auth.uid() = user_id);
CREATE POLICY "Users can insert own purchases" ON public.user_themes
  FOR INSERT WITH CHECK (auth.uid() = user_id);

-- User Settings policies
CREATE POLICY "Users can view own settings" ON public.user_settings
  FOR SELECT USING (auth.uid() = user_id);
CREATE POLICY "Users can update own settings" ON public.user_settings
  FOR UPDATE USING (auth.uid() = user_id);
CREATE POLICY "Users can insert own settings" ON public.user_settings
  FOR INSERT WITH CHECK (auth.uid() = user_id);

-- 3. FUNCTIONS & TRIGGERS
-- ============================================================================

-- Function: Auto-update updated_at timestamp
CREATE OR REPLACE FUNCTION public.update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Apply updated_at triggers
CREATE TRIGGER update_users_updated_at BEFORE UPDATE ON public.users
  FOR EACH ROW EXECUTE FUNCTION public.update_updated_at_column();
CREATE TRIGGER update_groups_updated_at BEFORE UPDATE ON public.groups
  FOR EACH ROW EXECUTE FUNCTION public.update_updated_at_column();
CREATE TRIGGER update_tasks_updated_at BEFORE UPDATE ON public.tasks
  FOR EACH ROW EXECUTE FUNCTION public.update_updated_at_column();
CREATE TRIGGER update_user_settings_updated_at BEFORE UPDATE ON public.user_settings
  FOR EACH ROW EXECUTE FUNCTION public.update_updated_at_column();

-- Function: Create user profile on signup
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

-- Function: Award coins on task completion
CREATE OR REPLACE FUNCTION public.award_coins_on_completion()
RETURNS TRIGGER AS $$
BEGIN
  IF NEW.completed = TRUE AND (OLD.completed = FALSE OR OLD.completed IS NULL) THEN
    UPDATE public.users
    SET coins = coins + (
      SELECT coins_per_task FROM public.user_settings WHERE user_id = NEW.user_id
    )
    WHERE id = NEW.user_id;
    NEW.coins_earned = (SELECT coins_per_task FROM public.user_settings WHERE user_id = NEW.user_id);
    NEW.completed_at = NOW();
  END IF;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER award_coins_trigger BEFORE UPDATE ON public.tasks
  FOR EACH ROW EXECUTE FUNCTION public.award_coins_on_completion();

-- Function: Create default groups based on persona
CREATE OR REPLACE FUNCTION public.create_default_groups()
RETURNS TRIGGER AS $$
DECLARE
  persona_groups TEXT[][];
BEGIN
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

-- 4. SEED DATA: Stock Themes
-- ============================================================================

INSERT INTO public.themes (name, description, is_premium, coin_price, money_price_cents, css_variables) VALUES
('Dark Cyberpunk', 'Default dark theme with neon accents', FALSE, 0, NULL, '{
  "--bg-primary": "#1a1a2e",
  "--bg-secondary": "#16213e",
  "--bg-tertiary": "#0f3460",
  "--text-primary": "#eaeaea",
  "--text-secondary": "#a0a0a0",
  "--accent-primary": "#ff00ff",
  "--accent-secondary": "#00ffff",
  "--glass-bg": "rgba(255, 255, 255, 0.05)",
  "--glass-border": "rgba(255, 255, 255, 0.1)"
}'::jsonb),

('Wellness Green', 'Calming green theme for wellness users', FALSE, 0, NULL, '{
  "--bg-primary": "#1a2e1a",
  "--bg-secondary": "#2d4a2d",
  "--bg-tertiary": "#3d5a3d",
  "--text-primary": "#e8f5e8",
  "--text-secondary": "#b8d4b8",
  "--accent-primary": "#10b981",
  "--accent-secondary": "#34d399",
  "--glass-bg": "rgba(16, 185, 129, 0.05)",
  "--glass-border": "rgba(16, 185, 129, 0.1)"
}'::jsonb),

('Creative Gradient', 'Vibrant gradient theme for creatives', FALSE, 0, NULL, '{
  "--bg-primary": "#1a1a2e",
  "--bg-secondary": "#2e1a3e",
  "--bg-tertiary": "#3e1a4e",
  "--text-primary": "#fef3e8",
  "--text-secondary": "#d4b8d8",
  "--accent-primary": "#ec4899",
  "--accent-secondary": "#f59e0b",
  "--glass-bg": "rgba(236, 72, 153, 0.05)",
  "--glass-border": "rgba(236, 72, 153, 0.1)"
}'::jsonb),

('Fitness Energy', 'High-energy red theme for fitness', FALSE, 0, NULL, '{
  "--bg-primary": "#2e1a1a",
  "--bg-secondary": "#4a2d2d",
  "--bg-tertiary": "#5a3d3d",
  "--text-primary": "#f5e8e8",
  "--text-secondary": "#d4b8b8",
  "--accent-primary": "#ef4444",
  "--accent-secondary": "#f97316",
  "--glass-bg": "rgba(239, 68, 68, 0.05)",
  "--glass-border": "rgba(239, 68, 68, 0.1)"
}'::jsonb),

('Midnight Blue', 'Premium deep blue with gold accents', TRUE, 500, 299, '{
  "--bg-primary": "#0a1929",
  "--bg-secondary": "#1a2941",
  "--bg-tertiary": "#2a3951",
  "--text-primary": "#f0f4f8",
  "--text-secondary": "#b0c4d8",
  "--accent-primary": "#ffd700",
  "--accent-secondary": "#ffa500",
  "--glass-bg": "rgba(255, 215, 0, 0.05)",
  "--glass-border": "rgba(255, 215, 0, 0.1)"
}'::jsonb),

('Neon Dreams', 'Ultra-vibrant premium neon theme', TRUE, 750, 499, '{
  "--bg-primary": "#0d0221",
  "--bg-secondary": "#1a0438",
  "--bg-tertiary": "#270650",
  "--text-primary": "#f0e6ff",
  "--text-secondary": "#c0a6ff",
  "--accent-primary": "#ff006e",
  "--accent-secondary": "#00f5ff",
  "--glass-bg": "rgba(255, 0, 110, 0.1)",
  "--glass-border": "rgba(0, 245, 255, 0.2)"
}'::jsonb);

-- ============================================================================
-- Migration Complete!
-- ============================================================================
```

---

## How Drag & Drop Works

### Moving Tasks Between Groups

When a user drags a sticky note from one section to another:

```javascript
// Frontend: Update task's group_id and position
await supabase
  .from('tasks')
  .update({ 
    group_id: newGroupId,
    position: newPosition 
  })
  .eq('id', taskId)
```

### Reordering Within a Group

When a user reorders tasks within the same section:

```javascript
// Update positions for affected tasks
await supabase
  .from('tasks')
  .update({ position: newPosition })
  .eq('id', taskId)
```

---

## Frontend Integration Examples

### 1. Fetch User's Groups and Tasks

```javascript
// Get all groups for logged-in user
const { data: groups } = await supabase
  .from('groups')
  .select('*')
  .order('position');

// Get all tasks for a specific group
const { data: tasks } = await supabase
  .from('tasks')
  .select('*')
  .eq('group_id', groupId)
  .order('position');
```

### 2. Create a New Task

```javascript
const { data, error } = await supabase
  .from('tasks')
  .insert({
    title: 'Complete project',
    group_id: groupId,
    color: '#fef3c7',
    position: 0 // Add to top
  })
  .select()
  .single();
```

### 3. Complete a Task (Earns Coins Automatically)

```javascript
// Trigger will automatically award coins
const { data } = await supabase
  .from('tasks')
  .update({ completed: true })
  .eq('id', taskId)
  .select()
  .single();

// coins_earned and completed_at are set by trigger
