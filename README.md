# SideQuest

A mobile app for real-life quests with friends: find a quest, complete it, and climb the friends leaderboard. Built with Expo (React Native) and Supabase. Not in active development since May 2026.

## Run it
1. `npm install`
2. Create `.env.local` with `EXPO_PUBLIC_SUPABASE_URL` and `EXPO_PUBLIC_SUPABASE_ANON_KEY`.
3. Apply the SQL files in `supabase/migrations/` to your Supabase project, in date order.
4. `npm start`

## Where things are
| Path | What |
|---|---|
| `app/` | Routes (Expo Router). `(tabs)/` has the five tabs |
| `src/screens/` | The screens those routes show |
| `src/context/` | Sign-in and app state |
| `src/lib/supabase/` | Supabase client and avatar upload |
| `supabase/migrations/` | Profiles, quests and leaderboard tables |
