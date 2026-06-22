# Daily Life Tracker Android Project Plan

## Goal

Build an Android-first tracker for workouts, diet, and daily activities with daily, weekly, monthly, and yearly dashboards. The app should support a dark and light theme, a photo-of-the-day section, and a weekly motivational Instagram post selected from the week's photos.

## Important Integration Notes

- WhatsApp personal chats cannot be passively read by a normal Android app. The practical first version should use Android's share sheet: you send or forward your activity text from WhatsApp into this tracker app.
- Fully automated WhatsApp ingestion requires the WhatsApp Business Cloud API, a business number, Meta app setup, webhook hosting, and approved templates/permissions.
- Instagram auto-posting requires an Instagram Creator or Business account connected to a Facebook Page, plus Meta Graph API permissions. Personal Instagram accounts cannot be automated this way.
- Photo posting should include a weekly approval step at first, so the app recommends one photo and you confirm before publishing.

## Recommended MVP

1. Manual and WhatsApp-share activity capture
2. Workout, diet, activity, mood, weight, sleep, and notes entries
3. Photo-of-the-day upload
4. Daily dashboard
5. Weekly dashboard with streaks, adherence, calories/macros, workout volume, and activity summary
6. Dark/light theme toggle
7. Weekly status and Instagram caption draft

## Recommended Stack

- Mobile app: Flutter
- Local database: SQLite via Drift
- Backend: Supabase
- Authentication: Supabase Auth
- File/photo storage: Supabase Storage
- Scheduled jobs: Supabase Edge Functions or GitHub Actions
- Charts: fl_chart
- Calendar/streak UI: table_calendar or custom Flutter widgets
- WhatsApp v1 input: Android share intent into the app
- WhatsApp v2 input: WhatsApp Business Cloud API webhook
- Instagram v1: weekly recommendation and caption draft
- Instagram v2: Meta Graph API publishing after approval

## Data Model

- users: profile, timezone, theme preference
- plans: planned workouts, meals, diets, and activities
- daily_logs: date, notes, sleep, water, mood, weight
- workout_logs: exercise, sets, reps, weight, duration, calories, completion status
- diet_logs: meal, food items, calories, protein, carbs, fat, completion status
- activity_logs: category, title, duration, priority, completion status
- photos: image path, date, tags, favorite flag, selected_for_week flag
- weekly_reports: summary, metrics, recommended photo, caption draft
- social_posts: platform, status, caption, photo, scheduled time, published URL

## Phases And Duration

| Phase | Duration | Output |
| --- | --- | --- |
| 0. Product setup | 2-3 days | Final workflow, screens, data fields, Meta integration decision |
| 1. App foundation | 1 week | Flutter app, auth, database, navigation, themes |
| 2. Tracker MVP | 2 weeks | Workout, diet, activity plans and daily logging |
| 3. Dashboards | 1-2 weeks | Daily, weekly, monthly, yearly dashboards |
| 4. Photo workflow | 1 week | Photo-of-the-day upload, gallery, weekly selection |
| 5. WhatsApp share input | 1 week | Share text from WhatsApp into the app and parse entries |
| 6. Weekly reports | 1 week | Status update, insight generation, Instagram caption draft |
| 7. Instagram publishing | 1-2 weeks | Meta API setup, approval flow, publish job |
| 8. Polish and release | 1 week | Testing, performance, Android build, Play Store/internal release |

Estimated MVP duration: 6-8 weeks.
Estimated full automation duration: 9-12 weeks, depending on Meta API approval and account setup.

## Screen Plan

- Today: planned vs completed workouts, meals, activities, photo of the day
- Log Entry: quick add for workout, diet, activity, note, and photo
- Planner: create reusable daily/weekly plans
- Dashboard: daily, weekly, monthly, yearly tabs
- Insights: adherence, streaks, best days, missed patterns, summary draft
- Photos: calendar gallery and weekly selected photo
- Settings: theme, timezone, integrations, export, privacy

## First Build Plan

1. Confirm whether the first app should use Flutter or React Native.
2. Create the Android app scaffold.
3. Implement local-only tracking first so the app works offline.
4. Add Supabase sync after the data model stabilizes.
5. Add Android share intent so WhatsApp messages can be shared into the app.
6. Add weekly report generation and photo recommendation.
7. Add Instagram approval and publishing only after Meta account prerequisites are ready.

## Meta Account Prerequisites

- Instagram Creator or Business account
- Facebook Page connected to Instagram
- Meta Developer app
- Instagram Graph API permissions
- Long-lived access token handling
- Privacy policy URL if the app moves beyond personal use

## Weekly Automation Created

A Codex automation named "Weekly work status draft" is active. It runs every Friday at 5:00 PM Asia/Calcutta and drafts a short weekly work status update from this workspace.

