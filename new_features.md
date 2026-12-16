---
name: new_features
description: New feature additions for IVAN habit tracker
metadata:
  type: project
---

## New Features for IVAN

Added Pomodoro timer, water tracking, sleep logging, reminders, and weekly summaries.

### 1. Pomodoro Timer

- Standalone timer with start/stop/reset
- 25-min work / 5-min break intervals
- Visual timer display with progress bar
- Tracks completed Pomodoros per day
- Links to exercise logging: completed Pomodoros can be logged as exercise minutes
- Persists daily count in localStorage
- Accessible from the Exercise tab

### 2. Water Tracking

- Daily water goal (configurable, default 8 glasses)
- Log water glasses consumed
- Visual progress bar showing glasses vs goal
- Streak tracking for consecutive days meeting goal
- "Glass" icons that fill as user logs water
- Auto-resets each day at midnight
- Accessible from profile/account tab

### 3. Sleep Logging

- Log hours of sleep per night
- Simple input: "How many hours did you sleep?"
- Track sleep consistency over days
- Display average sleep over 7/30 days
- Option to view sleep vs exercise correlation
- Integrates with daily check-in system
- Accessible from Exercise tab

### 4. Reminder/Notification System

- Browser notification permission request
- Daily check-in reminder (once per day)
- Customizable reminder time
- One-time allow prompt
- Settings to enable/disable
- Respects user consent

### 5. Weekly Summary Emails

- Within-app weekly summary display
- Shows: habits checked off, exercises logged, minutes, streaks, EXP earned
- "Share progress" button that generates a summary text
- Can copy to clipboard or simulate email send
- Displayed in a new "Weekly" tab section
- No actual email sending (client-side only), but generates shareable text

### Technical Implementation

- **Pomodoro**: `S.pomoSessions` array tracking {d, count, minutes} per day
- **Water**: `S.water` object {goal, consumed, lastReset}
- **Sleep**: `S.sleep` array {d, hours} per night
- **Reminders**: Browser Notification API with permission check
- **Weekly Summary**: Generated HTML string from existing data, displayed in new tab section

### Code Changes Summary

- Added `S.pomoSessions`, `S.water`, `S.sleep` to defaultState()
- `renderPomodoro()` function with UI
- `logWater()` function with goal tracking
- `logSleep()` function with hours input
- `checkReminder()` function for notification permission
- `renderWeeklySummary()` function generating summary HTML
- New "w" tab for Weekly summaries
- Integration with existing `save()` function for persistence
- Notification permission flow: check → request → grant → store preference

### User Flow

1. **Pomodoro**: User navigates to Exercise tab, clicks "Pomodoro Timer", starts work interval, gets break, can log minutes to exercise
2. **Water**: User sees daily glass progress in profile/account tab, clicks glass icons to log, tracks streak
3. **Sleep**: User logs hours in Exercise tab, data accumulates over days
4. **Reminders**: First visit prompts for notification permission, sets daily reminder time
5. **Weekly Summary**: User navigates to new "Weekly" tab, sees summary of the past 7 days

### Integration with Existing System

- All data persists in localStorage alongside habits/exercises/ranks
- EXP can be awarded for completed Pomodoros (e.g., +5 EXP per completed session)
- Water tracking ties into health goals but doesn't directly give EXP
- Sleep data shows alongside exercise for personal insights
- Reminders use browser notifications (opt-in only)
- Weekly summary uses existing data, no new database needed

### Visual Integration

- Pomodoro: Full-screen timer overlay with start/break/pause/reset buttons
- Water: Small progress bar in profile section with clickable glass icons
- Sleep: Simple input in exercise logging section
- Reminders: Setting toggle with permission status display
- Weekly Summary: Card displaying key metrics in a "report" format
