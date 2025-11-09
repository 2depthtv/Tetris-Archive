# Tetris 99 – Roadmap

A **complete, modern, mobile-first** Tetris experience built in **pure HTML + JS + CSS**.  
Below is the **official development roadmap** with features, priorities, and implementation status.

---

## **Version 1.0 – Core Game (Complete)**
| Feature | Status | Notes |
|-------|--------|-------|
| Classic Tetris gameplay | Done | 7 tetrominoes, rotation, collision |
| Smooth animations | Done | `requestAnimationFrame`, 60 FPS |
| Ghost piece | Done | Visual drop preview |
| Piece holding | Done | Hold + swap mechanic |
| Line clearing | Done | Score, combo, level progression |
| Hard drop | Done | Instant drop with `Space` |
| Mobile on-screen controls | Done | Touch buttons with keycap icons |
| Game Over screen | Done | Shake effect, restart button |
| Responsive layout | Done | Works on phone, tablet, desktop |

---

## **Version 1.1 – Mobile-First Polish (Next)**
> **Goal:** Perfect mobile experience

| Feature | Priority | Status |
|-------|--------|--------|
| **Touch swipe controls** | High | Not started |
| - Swipe left/right → move | | |
| - Swipe down → soft drop | | |
| - Swipe up → rotate | | |
| - Double tap → hard drop | | |
| **Vibration feedback** | Medium | Not started |
| - On hard drop, line clear | | |
| **Auto-pause on tab switch** | Medium | Not started |
| - `visibilitychange` API | | |
| **Battery-friendly mode** | Low | Not started |
| - Reduce FPS when idle | | |

---

## **Version 1.2 – Menu System & UX (Next)**
> **Goal:** Professional title screen + settings

| Feature | Priority | Status |
|-------|--------|--------|
| **Title Screen** | High | Not started |
| - Animated logo | | |
| - "Play", "Settings", "High Scores" | | |
| **Settings Panel** | High | Not started |
| - Music volume | | |
| - SFX volume | | |
| - Ghost piece toggle | | |
| - Control scheme (buttons / swipe) | | |
| **Pause Menu** | High | Not started |
| - Resume, Restart, Quit | | |
| **High Score (localStorage)** | Medium | Not started |
| - Top 5 with date | | |

---

## **Version 1.3 – Sound & Music (Next)**
> **Goal:** Immersive audio experience

| Feature | Priority | Status |
|-------|--------|--------|
| **Background Music** | High | Not started |
| - Loopable chiptune track | | |
| - Fade in/out on menu/game | | |
| **Sound Effects** | High | Not started |
| - Piece move (`tick`) | | |
| - Rotate (`click`) | | |
| - Soft drop (`whoosh`) | | |
| - Hard drop (`boom`) | | |
| - Line clear (`pop` × lines) | | |
| - Tetris (4 lines) → epic fanfare | | |
| - Game Over (`descending tone`) | | |
| **Audio Engine** | Done (planned) | Use `<audio>` + Web Audio API |

---

## **Version 1.4 – Better Level Pacing**
> **Goal:** Smooth, fair, addictive progression

| Feature | Priority | Status |
|-------|--------|--------|
| **Gravity Curve (Tetris 99 style)** | High | Not started |
| - Level 1: 800ms → Level 20: 100ms | | |
| - Formula: `dropInterval = max(53, 800 - (level-1)*35)` | | |
| **ARE (Entry Delay)** | Medium | Not started |
| - 200–400ms delay before new piece | | |
| **Lock Delay** | Medium | Not started |
| - 500ms grace period after landing | | |
| **T-Spin Detection** | Low | Not started |
| - Bonus points for T-Spin | | |
| **Back-to-Back Bonus** | Low | Not started |
| - Extra points for consecutive Tetrises | | |

---

## **Version 2.0 – Multiplayer Mode (Future)**
> **Goal:** True *Tetris 99* battle royale

| Feature | Priority | Status |
|-------|--------|--------|
| Online lobby (WebSocket) | Future | Not started |
| 99-player battle royale | Future | Not started |
| Garbage lines (attack) | Future | Not started |
| KO system | Future | Not started |
| Leaderboard | Future | Not started |

---

## **Tech Stack**
- **HTML5 Canvas** – Rendering
- **Vanilla JS** – Game logic
- **CSS Grid/Flex** – Responsive UI
- **Web Audio API** – Sound
- **localStorage** – Save data
- **No frameworks** – Lightweight, fast

---

## **Development Priorities (Next 2 Weeks)**

1. **Mobile Swipe Controls** (v1.1)
2. **Title + Settings Menu** (v1.2)
3. **Full Sound System** (v1.3)
4. **Improved Level Pacing** (v1.4)

---
