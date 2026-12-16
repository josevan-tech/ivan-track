---
name: social_features
description: IVAN social features upgrade - friends, leaderboards, activity feed, challenges
metadata:
  type: project
---

## Social Features Upgrade for IVAN

Added comprehensive social features to the IVAN habit and exercise tracker:

### Features Implemented

1. **Friends System** (max 20 friends):
   - Add friends by name via the Friends tab
   - Remove friends with confirmation
   - Friend list shows check-in streaks with daily tracking
   - LocalStorage persistence for friend data

2. **Weekly Leaderboard**:
   - Friends sorted by weekly check-in streaks
   - Top pal display at the bottom
   - Only shows friends who checked in that week

3. **Activity Feed**:
   - Recent friend check-ins from past 7 days
   - Profile avatar initials with "big" style for recent visitors
   - Card-based display in the profile/account section

4. **Friend Challenges**:
   - Daily challenge cards for each friend
   - "Check in today?" buttons
   - Integrates with existing EXP system

5. **UI Integration**:
   - New "Friends" tab in bottom navigation (between Food and Ranking)
   - Renders differently for guest vs logged-in users
   - Add friend input field appears when logged in
   - All actions flow through existing click handler

### Technical Details

- State: `S.friends` array added to defaultState()
- Persistence: localStorage `K` key now includes friends
- Functions: `addFriend()`, `removeFriend()`, `renderFriendsList()`, `renderLeaderboard()`, `renderActivityFeed()`, `renderFriendChallenges()`
- Click handlers: `addfriend`, `remfriend` actions
- Tiles: Updated TILES constant to use `go:f` action for Friends (was "soon:Friends are coming in Version 3")

### Usage

Users can:
1. Log in or continue as guest
2. Navigate to the "Friends" tab
3. Add friends by name
4. View streaks, leaderboard, and activity feed
5. Accept daily challenges from friends

All existing features (habits, exercises, ranks, themes, Supabase sync) continue to work alongside the new social features.