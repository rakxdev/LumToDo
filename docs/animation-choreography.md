# LumToDo - Animation Choreography System

**Project:** LumToDo
**Design Principle:** Subtle, smooth, purposeful animations that enhance UX without overwhelming
**Target:** 60 FPS performance on mobile devices
**Date:** 2025-11-10

---

## Animation Philosophy

### Core Principles

1. **Purposeful** - Every animation serves a functional purpose (feedback, transition, guidance)
2. **Subtle** - Animations should feel natural, not distracting
3. **Smooth** - 60 FPS minimum, no jank
4. **Fast** - Keep durations short (150-300ms for most)
5. **Consistent** - Use same easing functions throughout

### Performance Budget

- **CSS Transforms** - Preferred (GPU-accelerated)
- **Opacity Changes** - Acceptable (GPU-accelerated)
- **Avoid** - Width, height, left, right, top, bottom (causes reflow)
- **Target FPS** - 60 FPS minimum
- **Max Animation Duration** - 500ms (except special moments)

---

## Animation Library

### Easing Functions

```css
/* Define standard easing functions */
:root {
  --ease-out-expo: cubic-bezier(0.19, 1, 0.22, 1);
  --ease-out-back: cubic-bezier(0.34, 1.56, 0.64, 1);
  --ease-in-out-smooth: cubic-bezier(0.4, 0, 0.2, 1);
  --ease-spring: cubic-bezier(0.68, -0.55, 0.265, 1.55);
}
```

**When to Use:**
- `--ease-out-expo` - Most transitions (feels smooth & responsive)
- `--ease-out-back` - Bouncy, playful moments (task completion)
- `--ease-in-out-smooth` - Subtle, professional movements
- `--ease-spring` - Special moments only (level up, achievements)

---

## Animation Catalog

### 1. Page Load / Initial Render

**Element:** Main container
**Trigger:** Page load
**Purpose:** Professional entrance

```css
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.app-container {
  animation: fadeInUp 0.4s var(--ease-out-expo) forwards;
}
```

**Stagger children:**
```css
.group {
  animation: fadeInUp 0.3s var(--ease-out-expo) forwards;
  opacity: 0;
}

.group:nth-child(1) { animation-delay: 0.1s; }
.group:nth-child(2) { animation-delay: 0.15s; }
.group:nth-child(3) { animation-delay: 0.2s; }
.group:nth-child(4) { animation-delay: 0.25s; }
```

---

### 2. Sticky Note Appearance (New Task)

**Element:** Task card
**Trigger:** Task created
**Purpose:** Draw attention without disrupting

```css
@keyframes popIn {
  0% {
    opacity: 0;
    transform: scale(0.8) translateY(-10px);
  }
  70% {
    transform: scale(1.02);
  }
  100% {
    opacity: 1;
    transform: scale(1) translateY(0);
  }
}

.task-card.new {
  animation: popIn 0.3s var(--ease-out-back);
}
```

**Note:** Very subtle bounce (scale 1.02, not 1.1)

---

### 3. Task Completion

**Element:** Task card + coin indicator
**Trigger:** Swipe right or checkbox
**Purpose:** Satisfying feedback

```css
/* Task fade & shrink */
@keyframes completeTask {
  0% {
    opacity: 1;
    transform: scale(1);
  }
  50% {
    opacity: 0.5;
    transform: scale(0.98);
  }
  100% {
    opacity: 0.3;
    transform: scale(0.95);
  }
}

.task-card.completed {
  animation: completeTask 0.3s var(--ease-out-expo) forwards;
  text-decoration: line-through;
}

/* Coin pop-up */
@keyframes coinPop {
  0% {
    opacity: 0;
    transform: translateY(0) scale(0.5);
  }
  50% {
    opacity: 1;
    transform: translateY(-30px) scale(1.2);
  }
  100% {
    opacity: 0;
    transform: translateY(-60px) scale(0.8);
  }
}

.coin-indicator {
  animation: coinPop 0.8s var(--ease-out-expo);
  position: absolute;
  pointer-events: none;
}
```

**Particle Effect** (Optional, only on completion):
- 3-5 small particles
- Radiate outward from task
- Fade out after 0.5s
- Use requestAnimationFrame for smooth motion

---

### 4. Swipe Gesture Feedback

**Element:** Task card
**Trigger:** User swiping (touchmove)
**Purpose:** Visual feedback during interaction

```css
.task-card.swiping {
  transition: transform 0.1s linear;
  /* Applied via JS: transform: translateX(${swipeDistance}px) */
}

/* Swipe right (complete) - green tint */
.task-card.swipe-right-hint {
  background: linear-gradient(
    to right,
    rgba(16, 185, 129, 0.1),
    transparent 50%
  );
}

/* Swipe left (delete) - red tint */
.task-card.swipe-left-hint {
  background: linear-gradient(
    to left,
    rgba(239, 68, 68, 0.1),
    transparent 50%
  );
}
```

**Spring back** if swipe released without completing:
```css
.task-card.spring-back {
  transition: transform 0.3s var(--ease-out-back);
  transform: translateX(0) !important;
}
```

---

### 5. Drag & Drop

**Element:** Task card being dragged
**Trigger:** Long press or drag start
**Purpose:** Indicate draggable state

```css
.task-card.dragging {
  opacity: 0.8;
  transform: scale(1.05) rotate(3deg);
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
  transition: transform 0.15s var(--ease-out-expo),
              opacity 0.15s;
  cursor: grabbing;
  z-index: 1000;
}

/* Drop zone highlight */
.group.drop-zone-active {
  background: var(--accent-primary);
  opacity: 0.1;
  transition: opacity 0.15s;
}

/* Snap to position after drop */
.task-card.dropped {
  transition: transform 0.25s var(--ease-out-expo);
  transform: scale(1) rotate(0deg);
}
```

---

### 6. Group Expand/Collapse

**Element:** Group container
**Trigger:** Pinch or button click
**Purpose:** Space management

```css
@keyframes expandGroup {
  from {
    max-height: 60px;
    opacity: 0.7;
  }
  to {
    max-height: 1000px;
    opacity: 1;
  }
}

.group.collapsed {
  max-height: 60px;
  overflow: hidden;
  transition: max-height 0.3s var(--ease-in-out-smooth),
              opacity 0.3s;
}

.group.expanded {
  animation: expandGroup 0.3s var(--ease-out-expo);
}

/* Rotate expand icon */
.group-header-icon {
  transition: transform 0.3s var(--ease-out-expo);
}

.group.collapsed .group-header-icon {
  transform: rotate(-90deg);
}
```

---

### 7. Modal Animations

**Element:** Modal dialog (theme store, settings)
**Trigger:** Open/close
**Purpose:** Smooth overlay transitions

```css
/* Overlay fade in */
@keyframes overlayFadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

.modal-overlay {
  animation: overlayFadeIn 0.2s var(--ease-out-expo);
  backdrop-filter: blur(5px);
  transition: backdrop-filter 0.3s;
}

/* Modal slide up */
@keyframes modalSlideUp {
  from {
    opacity: 0;
    transform: translateY(50px) scale(0.95);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

.modal-content {
  animation: modalSlideUp 0.3s var(--ease-out-expo);
}

/* Close animation */
.modal.closing .modal-content {
  animation: modalSlideUp 0.2s var(--ease-out-expo) reverse;
}
```

---

### 8. Theme Switch

**Element:** Entire app
**Trigger:** User selects new theme
**Purpose:** Smooth color transition

```css
/* Apply transition to root variables */
:root {
  transition: background-color 0.4s var(--ease-in-out-smooth),
              color 0.4s var(--ease-in-out-smooth);
}

* {
  transition-property: background-color, color, border-color;
  transition-duration: 0.4s;
  transition-timing-function: var(--ease-in-out-smooth);
}

/* Disable transitions during drag/gestures */
.no-transition * {
  transition: none !important;
}
```

**Flash effect** (optional, very subtle):
```css
@keyframes themeFlash {
  0%, 100% {
    opacity: 1;
  }
  50% {
    opacity: 0.95;
  }
}

body.theme-switching {
  animation: themeFlash 0.5s;
}
```

---

### 9. Button/Tap Feedback

**Element:** Any interactive element
**Trigger:** Click/tap
**Purpose:** Tactile feedback

```css
.button, .clickable {
  transition: transform 0.1s var(--ease-out-expo),
              opacity 0.1s;
}

.button:active, .clickable:active {
  transform: scale(0.95);
  opacity: 0.8;
}

/* Ripple effect (optional) */
@keyframes ripple {
  to {
    transform: scale(4);
    opacity: 0;
  }
}

.ripple-effect {
  position: absolute;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.6);
  width: 20px;
  height: 20px;
  animation: ripple 0.6s;
}
```

---

### 10. Loading States

**Element:** Skeleton loaders or spinners
**Trigger:** Data fetching
**Purpose:** Indicate loading without blocking

```css
/* Skeleton pulse */
@keyframes skeletonPulse {
  0%, 100% {
    opacity: 0.6;
  }
  50% {
    opacity: 0.3;
  }
}

.skeleton {
  background: var(--glass-bg);
  border-radius: 4px;
  animation: skeletonPulse 1.5s infinite var(--ease-in-out-smooth);
}

/* Spinner (subtle) */
@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

.spinner {
  width: 20px;
  height: 20px;
  border: 2px solid var(--glass-border);
  border-top-color: var(--accent-primary);
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}
```

---

### 11. Notification Toast

**Element:** Toast message
**Trigger:** Action feedback (error, success)
**Purpose:** Non-intrusive notification

```css
@keyframes toastSlideIn {
  from {
    opacity: 0;
    transform: translateY(-20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.toast {
  animation: toastSlideIn 0.3s var(--ease-out-expo);
  position: fixed;
  top: 20px;
  right: 20px;
  z-index: 9999;
}

.toast.closing {
  animation: toastSlideIn 0.2s var(--ease-out-expo) reverse;
}
```

---

### 12. Particle Effects (Task Completion)

**Element:** Canvas or CSS particles
**Trigger:** Task marked complete
**Purpose:** Celebratory moment (VERY subtle)

**Implementation:**
```javascript
function createParticles(x, y) {
  const particles = 5
  const colors = [
    'var(--accent-primary)',
    'var(--accent-secondary)'
  ]
  
  for (let i = 0; i < particles; i++) {
    const particle = document.createElement('div')
    particle.className = 'particle'
    particle.style.left = `${x}px`
    particle.style.top = `${y}px`
    particle.style.background = colors[i % 2]
    
    const angle = (Math.PI * 2 * i) / particles
    const velocity = 50
    const tx = Math.cos(angle) * velocity
    const ty = Math.sin(angle) * velocity
    
    particle.style.setProperty('--tx', `${tx}px`)
    particle.style.setProperty('--ty', `${ty}px`)
    
    document.body.appendChild(particle)
    
    setTimeout(() => particle.remove(), 600)
  }
}
```

```css
@keyframes particleFloat {
  to {
    transform: translate(var(--tx), var(--ty));
    opacity: 0;
    scale: 0.5;
  }
}

.particle {
  position: fixed;
  width: 6px;
  height: 6px;
  border-radius: 50%;
  pointer-events: none;
  animation: particleFloat 0.6s var(--ease-out-expo);
  z-index: 9999;
}
```

---

## Animation Orchestration

### Sequence Priority

1. **Immediate (0ms)** - Button press, tap feedback
2. **Fast (100-200ms)** - Swipe feedback, hover states
3. **Standard (250-350ms)** - Task creation, transitions
4. **Slow (400-500ms)** - Modal open/close, theme switch
5. **Special (600-800ms)** - Particle effects, celebrations

### Performance Optimization

```javascript
// Use requestAnimationFrame for smooth animations
function animate() {
  // Update positions, states
  requestAnimationFrame(animate)
}

