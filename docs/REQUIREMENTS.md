# Requirements Draft

## Core User Stories

- As a user, I can define planned workouts, diet items, and activities for each day.
- As a user, I can mark planned items as complete, skipped, or partially complete.
- As a user, I can add quick logs from typed text.
- As a user, I can share text from WhatsApp into the tracker app.
- As a user, I can view daily, weekly, monthly, and yearly progress.
- As a user, I can upload one photo of the day.
- As a user, I can receive a weekly recommended motivational photo and caption.
- As a user, I can approve a weekly Instagram post before publishing.
- As a user, I can switch between dark and light themes.

## MVP Acceptance Criteria

- The app runs on Android.
- A user can create, edit, complete, and delete workout, diet, and activity entries.
- Dashboard tabs show daily, weekly, monthly, and yearly summaries.
- The app supports dark and light mode.
- The Today screen has a photo-of-the-day section.
- WhatsApp text can be sent to the app via Android share sheet.
- Weekly report text can be generated inside the app.
- Instagram output exists as a caption and selected image draft, even before API publishing is enabled.

## Initial Metrics

- Workout completion percentage
- Diet adherence percentage
- Activity completion percentage
- Workout minutes
- Calories and macros, if provided
- Streaks by category
- Weekly consistency score
- Monthly trend
- Yearly active days

## Open Decisions

- Flutter or React Native
- Local-only first or cloud sync from day one
- Manual Instagram approval or full auto-posting
- WhatsApp share-to-app only or WhatsApp Business API
- Whether diet tracking requires calorie/macro database integration

