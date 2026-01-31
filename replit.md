# The Rep Quest - Gamified Fitness RPG

## Overview
The Rep Quest is a gamified social fitness app where real-world workouts and meals earn XP points, level up a customizable character, and allow users to compete with their gym and friends.

**Stack**: React Native (Expo) + Express.js backend  
**Theme**: Dark mode with Energy Red (#FF3B30), Victory Gold (#FFD60A), and Neon Cyan (#00D9FF) accents

## Recent Changes
- 2026-01-25: Stats screen, macro tracking, and interactive challenges
  - Stats button (bar chart icon) in top-left header opens Stats & History modal
  - Stats modal with two tabs: XP Progress (weekly bar chart) and Macro Goals (donut charts)
  - Weekly XP chart showing workouts, meals, cardio per day with totals
  - Macro donut charts showing daily protein/carbs/fat progress vs goals
  - Macro tracking in meal logging with manual input or AI estimates
  - AI meal analysis now returns estimated macros (protein, carbs, fat, calories)
  - Interactive daily challenges: tap to complete (10 XP) or send to gymbro for verification (25 XP)
  - First daily challenge: "Hydration Hero" - Drink 4 litres of water
  - Weekly challenges that reset on Mondays (first: "Perfect Day")
  - Clickable workout history in Profile to view exercise details, sets, reps, photos
  - Login simplified to username + password only (no email required)
- 2026-01-25: Cardio logging and enhanced leveling system
  - New Cardio tab in Log modal (Workout/Meal/Cardio)
  - Cardio types: Running, Cycling, Swimming, Rowing, Elliptical, Stairmaster, Walking, HIIT, Other
  - Duration options: 15, 20, 30, 45, 60, 90 min (with custom option)
  - Intensity: Low (15 XP) or High (30 XP), also 30+ min sessions earn 30 XP
  - Linear incremental leveling: Level 1=250 XP, Level 2=+500, Level 3=+750, etc.
  - Level badge displayed next to profile emblem in header (golden badge)
  - Profile pictures shown in Quest screen greeting and leaderboard avatars
  - 5 bot users for leaderboard demo (IronMike, GainzQueen, BeastMode99, LiftLord, SwolePatrol)
  - 2 bot duo partnerships for duo leaderboard demo
- 2026-01-25: Navigation restructure and Rivalries feature
  - Profile moved to emblem icon in top-right header (opens as full-screen modal)
  - New Rivalries tab replaces Profile tab (5 tabs: Quest, Gyms, Log, Rivals, Battle)
  - Multi-gym membership support (users can join/leave multiple gyms)
  - Rivalry challenges with custom end dates using DateTimePicker
  - Profile displays all joined gyms as visual badges
  - User/duo search for creating rivalry challenges
- 2026-01-25: Comprehensive feature update with all 13 requested features
  - Persistent auto-login that persists after app updates
  - Gym confirmation dialog before setting home gym
  - Real gym member counts (no fake data - based on actual user selections)
  - Gym leaderboard showing combined XP of all members
  - User search functionality to view other user profiles
  - Duo leaderboard for Gymbro partnerships
  - Profile customization: bio, Max Bench/Squat/Deadlift, Goals, Achievements
  - Profile picture upload capability
  - Workout history display with names, dates, and times
  - kg/lbs unit selector for weight tracking
  - Optional sets/reps with workout naming
  - Flat 75 XP per workout + 25 XP photo bonus (no volume calculations)
  - 290+ Australian gyms database
- 2026-01-24: Initial MVP build with all core features
  - Login/signup flow with local AsyncStorage persistence
  - Quest screen with daily quests, streaks, and XP bar
  - Gym selection and leaderboards
  - Workout logging with photo verification
  - Meal logging with clean/moderate/cheat classification
  - Profile screen with stats and achievements
  - Battle screen with global leaderboards

## Project Architecture

### Frontend (client/)
- **App.tsx**: Root component with font loading and navigation
- **navigation/**: Tab-based navigation with 5 tabs (Quest, Gyms, Log, Rivals, Battle). Profile accessible via top-right emblem icon (full-screen modal)
- **screens/**: All app screens (Login, Quest, Gyms, Battle, Profile, Rivalries, LogWorkout, LogMeal, LogCardio, Stats)
- **components/**: Reusable UI components (XPBar, StreakCard, QuestCard, GymCard, LeaderboardItem, etc.)
- **constants/theme.ts**: Design system with colors, spacing, typography, and XP calculations
- **lib/storage.ts**: AsyncStorage utilities for local data persistence
- **lib/mockData.ts**: Mock data for gyms, leaderboards, badges, and exercises
- **hooks/useUserProfile.ts**: User profile state management

### Backend (server/)
- **index.ts**: Express server with CORS, body parsing, and static file serving
- **routes.ts**: API route registration

### Shared (shared/)
- **schema.ts**: Database schema definitions (currently unused, using local storage)

## Key Features
1. **XP & Leveling System**: Earn XP from workouts, meals, and cardio. Linear incremental leveling (250 XP base, +250 per level)
2. **Workout Logging**: Log exercises with sets/reps/weight, photo verification for bonus XP (75 XP + 25 photo bonus)
3. **Meal Tracking**: AI-analyzed meals classified as clean/moderate/cheat for different XP rewards
4. **Cardio Logging**: Log cardio sessions with type, duration, intensity (15-30 XP)
5. **Streaks**: Track consecutive workout and meal streaks for bonus multipliers
6. **Gym Selection**: Choose from 290+ Australian gyms, multi-gym membership support
7. **Leaderboards**: Global, gym, and duo rankings with bot users for demo
8. **Rivalries**: Challenge users or duos to fitness competitions

## User Preferences
- Dark theme by default (forced dark mode)
- Montserrat for headings, Inter for body text
- Haptic feedback on key interactions
- Pull-to-refresh on scrollable screens

## Running the App
- Frontend: `npm run expo:dev` (port 8081)
- Backend: `npm run server:dev` (port 5000)
- Scan QR code in Expo Go to test on physical device
