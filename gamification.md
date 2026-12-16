---
name: gamification_enhancements
description: Gamification system upgrades for IVAN habit tracker
metadata:
  type: project
---

## Gamification Enhancements for IVAN

Added badge system, level progression, and milestone tracking to complement the existing rank system.

### Features Implemented

1. **Badge/Achievement System**
   - Automatic badges for milestones:
     - 7-day streak streak badge
     - 30-day streak badge
     - 100 exercises logged badge
     - First habit added badge
     - First exercise logged badge
     - Weekly chest opened badge
   - Badges display on profile/prow area
   - Unlock animations when earned

2. **Level/Progression System**
   - EXP-to-level conversion beyond rank tiers
   - Level display on profile card
   - "Level up" animation when thresholds crossed
   - Current level and progress bar shown

3. **Milestone Notifications**
   - Toast notifications when badges earned
   - Progress tracking toward next milestone
   - Visible counters for days/activities

4. **Enhanced Rank Display**
   - Rank shown with level indicator
   - Combined rank + level on profile
   - Progress toward next rank tier

### Technical Details

- Badge tracking stored in `S.badges` array (localStorage)
- Level calculated from total EXP: `level = Math.floor(totalEXP / 100) + 1`
- Badges awarded automatically when conditions met
- Level-up threshold: 100 EXP per level
- Badges displayed on the prow area of home tab

### Badge Definitions

| Badge | Condition |
|-------|-----------|
| Streak Master | 7-day check-in streak |
| Dedicated | 30-day check-in streak |
| Exercise enthusiast | 100 exercises logged |
| Habit starter | First habit added |
| Active | First exercise logged |
| Weekend warrior | Weekly chest opened |

### Visual Integration

- Badges appear on the prow section of home view
- Level displayed alongside rank (e.g., "Seed III (Level 3)")
- Level-up toast with animation
- Progress bar showing EXP toward next level

### Code Changes Summary

- Added `S.badges` initialization in defaultState()
- `checkBadges()` function auto-awards badges
- `calculateLevel()` derives level from total EXP
- `renderProw()` enhanced to show level + badges
- Toast notifications for badge earns
- Level-up detection in render/checkRank cycle

### Usage

Users naturally earn badges by using the app:
- Check in daily → earn streak badges
- Log exercises → earn exercise badges
- Open weekly chests → earn chest badge
- Add first habit → earn starter badge

All badges are automatic — no manual claiming needed.