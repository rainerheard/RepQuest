# The Rep Quest — Design Guidelines

## Brand Identity

**Purpose**: Transform mundane workout tracking into an epic quest where every rep matters. Users compete, level up, and earn social status through real fitness achievements.

**Aesthetic Direction**: **Bold/Striking** meets **Retro-Futuristic Gaming**
- High-contrast, energy-driven design inspired by arcade games and fighting games
- Sharp angular elements paired with smooth gradients
- Achievement-focused UI that celebrates every win
- Competitive but not intimidating—approachable intensity

**Memorable Element**: The XP bar is ALWAYS visible. Every action shows immediate visual feedback of progress—numbers fly, bars fill, level-up animations explode. Users should FEEL the dopamine hit.

---

## Navigation Architecture

**Root Navigation**: Tab Navigation (5 tabs with center action)

Tabs (left to right):
1. **Quest** (Home/Feed) - Daily quests, activity feed, streaks
2. **Gyms** - Gym leaderboards, gym wars, rivalry hub
3. **Log** (Center FAB) - Quick-log workout or meal (modal)
4. **Profile** - Avatar, stats, achievements, settings
5. **Battle** - Live leaderboards, active rivalries, competitions

**Auth Flow**: Stack-only modal for login/signup (email + SSO)

---

## Screen-by-Screen Specifications

### 1. Quest (Home)
- **Purpose**: Daily motivation hub, streaks, quests, social feed
- **Header**: Transparent, avatar icon (left), notification bell (right), large "Quest" title
- **Layout**: 
  - Scrollable root (top inset: headerHeight + 24px)
  - Streak cards at top (fire emoji counter, days)
  - Daily quest cards (3 cards, progress bars)
  - Activity feed below (friends' workouts, level-ups, badges)
  - Floating XP bar anchored to bottom (above tab bar)
- **Safe Area**: Bottom inset = tabBarHeight + 24px

### 2. Gyms
- **Purpose**: Browse gyms, view gym leaderboards, manage rivalries
- **Header**: Transparent, search icon (right), "Gyms" title
- **Layout**:
  - Scrollable root (top inset: headerHeight + 24px)
  - "My Gym" hero card (gym name, rank, members online)
  - Gym Wars section (active battles, countdown timers)
  - Nearby Gyms list (distance, member count, rivalry button)
- **Safe Area**: Bottom inset = tabBarHeight + 24px

### 3. Log (Modal)
- **Purpose**: Quick-log workout or meal with photo verification
- **Header**: Custom header, "Cancel" (left), "Log Workout / Meal" title, "Done" (right, disabled until valid)
- **Layout**:
  - Non-scrollable form
  - Tab switcher at top (Workout | Meal)
  - Camera upload area (large, prominent)
  - Form fields below (sets/reps OR meal type)
  - Submit at bottom (full-width button)
- **Safe Area**: Top = insets.top + 24px, Bottom = insets.bottom + 24px

### 4. Profile
- **Purpose**: Avatar customization, stats, achievements, settings
- **Header**: Transparent, settings gear (right), username title
- **Layout**:
  - Scrollable root (top inset: headerHeight + 24px)
  - Avatar display (large, tappable to customize)
  - Level badge overlay
  - XP progress bar
  - Stats grid (workouts, meals, PRs, streaks)
  - Achievements section (badge gallery)
  - Friends/Gymbros list
  - Settings at bottom
- **Safe Area**: Bottom inset = tabBarHeight + 24px

### 5. Battle (Leaderboards)
- **Purpose**: Live competition hub, rankings, rival tracking
- **Header**: Transparent, filter icon (right), "Battle" title
- **Layout**:
  - Scrollable list (top inset: headerHeight + 24px)
  - Segmented control (Global | Gym | Duo | Group)
  - Top 3 podium display (medals, avatars)
  - Ranked list below (rank, avatar, username, XP)
  - User's rank card pinned at bottom (floating, semi-transparent)
- **Safe Area**: Bottom inset = tabBarHeight + 80px (user rank card + tab bar)

### 6. Avatar Customizer (Modal from Profile)
- **Purpose**: Full-screen avatar editor
- **Header**: Custom, "Cancel" (left), "Save" (right)
- **Layout**:
  - Avatar preview centered (60% of screen)
  - Bottom sheet with customization options (body, hair, clothes, accessories)
  - Horizontal scrollable pickers for each category
- **Safe Area**: Top = insets.top + 24px, Bottom = insets.bottom + 24px

### 7. Login/Signup (Stack)
- **Purpose**: Onboarding authentication
- **Header**: None
- **Layout**:
  - Non-scrollable, centered content
  - App logo + "Rep Quest" title at top
  - SSO buttons (Apple, Google) stacked
  - "Or sign in with email" divider
  - Email/password form (only if tapped)
  - Privacy/terms links at bottom (small text)
- **Safe Area**: Top = insets.top + 24px, Bottom = insets.bottom + 24px

---

## Color Palette

**Primary (Energy Red)**: #FF3B30 — Action buttons, XP gains, level-ups
**Secondary (Victory Gold)**: #FFD60A — Achievements, streaks, highlights
**Accent (Neon Cyan)**: #00D9FF — Rivalries, battle mode, notifications

**Background**: #0A0E27 (deep space blue, not pure black)
**Surface**: #1C2333 (elevated cards, modals)
**Surface Variant**: #2A3244 (nested cards, input fields)

**Text Primary**: #FFFFFF
**Text Secondary**: #A0A8C0
**Text Disabled**: #4A5366

**Semantic**:
- Success (Gain): #34C759
- Warning (Cheat Meal): #FF9500
- Error: #FF3B30

---

## Typography

**Primary Font**: **Montserrat** (Google Font) — Bold, athletic, modern
**Body Font**: **Inter** (Google Font) — Clean readability for stats/details

**Type Scale**:
- Hero (Level/XP): Montserrat Bold, 48px
- Title 1 (Screen headers): Montserrat Bold, 32px
- Title 2 (Section headers): Montserrat SemiBold, 24px
- Title 3 (Card headers): Montserrat SemiBold, 18px
- Body Large: Inter Medium, 16px
- Body: Inter Regular, 14px
- Caption: Inter Regular, 12px
- Label (Buttons): Montserrat SemiBold, 16px

---

## Visual Design

**Icons**: Feather icons from @expo/vector-icons (sharp, minimal)
**Touchable Feedback**: Scale down to 0.95 on press + reduce opacity to 0.7
**Floating Elements** (XP bar, FAB, user rank card):
- shadowOffset: {width: 0, height: 2}
- shadowOpacity: 0.10
- shadowRadius: 2
- elevation: 4 (Android)

**Cards**: 16px border radius, #1C2333 background, subtle border (#2A3244, 1px)
**Buttons**: 
- Primary: #FF3B30 background, white text, 12px border radius
- Secondary: Transparent background, #FF3B30 border (2px), #FF3B30 text

---

## Assets to Generate

### Required
1. **icon.png** — App icon featuring stylized "R" with muscle flex silhouette, red/gold gradient — WHERE USED: Device home screen
2. **splash-icon.png** — Same as app icon on dark background — WHERE USED: App launch screen
3. **empty-quests.png** — Character standing at quest board, looking eager — WHERE USED: Quest screen when no active quests
4. **empty-gyms.png** — Empty gym with lifting platform, "Find Your Arena" — WHERE USED: Gyms screen when no gym selected
5. **empty-leaderboard.png** — Podium with spotlight, "Be The First" — WHERE USED: Battle screen when leaderboard empty
6. **empty-achievements.png** — Locked treasure chest with keyhole — WHERE USED: Profile achievements when none earned

### Avatars (3 presets)
7. **avatar-beginner.png** — Basic starter avatar, neutral pose — WHERE USED: Default profile avatar
8. **avatar-intermediate.png** — Slightly muscular, confident pose — WHERE USED: Level 10+ unlock
9. **avatar-advanced.png** — Highly athletic, powerful pose — WHERE USED: Level 25+ unlock

### Illustrations
10. **levelup-burst.png** — Explosive star burst with "LEVEL UP" — WHERE USED: Level-up animation overlay
11. **rival-challenge.png** — Two figures facing off, lightning between — WHERE USED: Rivalry creation screen
12. **gym-war-banner.png** — Two gym logos clashing, "VS" in center — WHERE USED: Gym Wars feature header

**Asset Style**: Flat illustration with bold outlines, limited color palette (red, gold, cyan, white), athletic/gaming aesthetic, NOT cartoonish.