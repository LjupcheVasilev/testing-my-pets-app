# My Pets Hub - Testing Plan

This document outlines the core features, use cases, testing scenarios, and edge cases required to prepare the My Pets Hub application for App Store submission. It covers both the frontend mobile paths and their corresponding backend use cases.

## 1. Authentication & Onboarding

The first impression of the app. Tests must ensure a smooth signup and login experience.

- **Scenarios**:
  1.  **New User Registration**: Test creating a new account using email/password. Verify validation (e.g., weak passwords, invalid emails). _(Backend: Profile/Auth)_
  2.  **Social Login**: Test Apple and Google SSO sign-in flows. Ensure the native modal appears correctly.
  3.  **Returning User Login**: Test logging in with an existing account.
  4.  **Password Reset**: Request a password reset link and successfully change the password via the forgot password flow.
  5.  **Onboarding Flow**: Complete the multi-step onboarding (Personalize, Weight, Litter, Medication, Activity). Verify that skipping or completing each step saves preferences correctly. _(Frontend: `app/onboarding`)_
  6.  **Paywall Subscription**: Test the paywall screen display. Using a sandbox account, mock a successful and failed subscription purchase. _(Frontend: `paywall.tsx`)_

- **Edge Cases**:
  - **Network Loss**: Disconnect the internet during signup/login and verify appropriate error messaging (no infinite loading spinners).
  - **Backgrounding App**: Start onboarding, background the app, and reopen it 5 minutes later to ensure state is preserved.
  - **Form Validation**: Attempt to submit forms with extremely long strings, emojis, and special characters in the email/name fields.
  - **Expired Sessions**: Test the app's behavior when the authentication token expires (should gracefully redirect to the login screen).
  - **Deep Link Password Reset**: Trigger a password reset email. Open the deep link (`my-pets-hub://reset-password`). Verify the app navigates to the reset-password screen and allows setting a new password. _(Frontend: `app/(auth)/reset-password.tsx`)_
  - **Email Confirmation Universal Link (Cold Start)**: Register a new account. Open the confirmation email and tap the link while the app is fully closed. Verify the app opens, the `(auth)/confirm` screen shows "Verifying your email…", sets the session via the token hash, and redirects to onboarding or tabs. _(Frontend: `app/(auth)/confirm.tsx`)_
  - **Email Confirmation Universal Link (Foreground)**: Open the confirmation link while the app is already running in the foreground. Verify the Linking listener in `_layout.tsx` catches the URL and routes to `/confirm` with the URL passed as a param. Verify the same session-setting and redirect flow completes correctly.
  - **Expired or Already-Used Confirmation Link**: Tap a confirmation link that has already been used or has expired. Verify an alert "This link may have expired. Please try registering again." appears and the user is redirected to the login screen without a crash.
  - **Onboarding Paywall vs Expired Paywall**: The onboarding paywall (`app/onboarding/paywall.tsx`) shows "Start your 14-day free trial" messaging. The main paywall (`app/paywall.tsx`) shows "Your Subscription Has Expired" with re-subscription messaging. Verify the correct variant is shown based on context.
  - **Restore Purchases**: On the paywall screen, tap "Restore Purchases." Verify `restorePurchases()` is called and, if the user has an active entitlement, access is granted without re-purchasing.
  - **Trial Days Display**: During an active trial, verify `trialDaysLeft` displays correctly. Verify the UI shows the correct number of remaining trial days.
  - **Subscription Expiration During Use**: Simulate a subscription expiring while the user is actively using the app. The `CustomerInfoUpdateListener` should detect the change. Verify the route guard redirects to the paywall.
  - **User Cancels Purchase**: During a purchase flow, cancel the native purchase modal. Verify the app handles the cancellation gracefully without crashing, leaving the user on the paywall.
  - **Session Hydration on Cold Start**: Force-kill the app while authenticated. Relaunch. Verify the session is rehydrated from Supabase without showing a login screen and the splash screen stays visible during data preload.
  - **Personalization Validation**: On the personalization screen, attempt to proceed without selecting any health interests. Verify the "Continue" button requires at least one selection.

## 2. Core Navigation & Dashboard

The main interface where users land post-login.

- **Scenarios**:
  1.  **Main Tab Bar**: Tap through all main tabs (Home/Dashboard, Timeline, Tasks, Pets, More/Profile) to ensure no crashes and correct screen loading without visual glitches.
  2.  **Dashboard Data Loading**: Verify the dashboard aggregates data accurately (e.g., upcoming tasks, recent timeline events, quick health stats). Ensure loading states (spinners/skeletons) show while fetching. _(Backend: `GetPetDashboardUseCase`)_
  3.  **Tab Swiping**: The tab bar uses PagerView. Verify that swiping left/right between tabs works correctly (not just tapping tab icons). Verify boundary swipes (swiping left on first tab, right on last tab) show bounce animations. _(Frontend: `TabPagerProvider`, `FloatingTabBar.tsx`)_
  4.  **404 Handler**: Navigate to a non-existent route via deep linking. Verify the `+not-found.tsx` screen renders with appropriate messaging.

- **Edge Cases**:
  - **Empty States**: View the dashboard immediately after creating an account (no pets) and after adding a pet but no data. Provide clear calls to action.
  - **Rapid Navigation**: Tap quickly between tabs to trigger race conditions or UI rendering issues (ensure previous requests are cancelled or don't overwrite new screen state).
  - **Deep Linking**: Test launching the app from a push notification while the app is fully closed and when it's just backgrounded.
  - **Route Guard Race Conditions**: The route guard checks auth, subscription, and pet count simultaneously with a 100ms debounce. Test rapid session changes (e.g., token expiration during a navigation) to verify no infinite redirect loops or screen flashes occur. _(Frontend: `app/_layout.tsx`)_
  - **In-Flight Request Deduplication**: Rapidly switch between pets on the dashboard. Verify that stale data from a previously selected pet does not overwrite the currently selected pet's data (health data has a 60-second stale threshold and in-flight deduplication). _(Frontend: `PetContext.tsx`)_

## 3. Pet Management

Creating and managing profiles for pets is the core entity of the app.

- **Scenarios**:
  1.  **Create Pet**: Add a newly registered pet with a photo, name, breed, and birthdate. Verify the photo uploads successfully (S3 Presigned URLs). _(Backend: `CreatePetUseCase`, `GetPresignedUploadUrlUseCase`)_
  2.  **Edit Pet Details**: Update a pet's profile information and verify changes persist across the app. Both the owner and shared users (with accepted `pet_shares`) can edit pet profiles via `hasPetAccess`. _(Backend: `UpdatePetUseCase`)_
  3.  **Delete Pet**: Remove a pet and ensure all associated data (tasks, timeline, medical) is cascade-deleted or hidden from the user. _(Backend: `DeletePetUseCase`)_
  4.  **Switch Pets**: If the user has multiple pets, ensure switching the context updates the dashboard, tasks, and feature views appropriately for the selected pet.

- **Edge Cases**:
  - **Large File Uploads**: Try uploading a very large image file (>10MB) or an unsupported file type for the pet's avatar. The app enforces a hard 10 MB client-side limit — verify a validation error appears before any upload attempt, not a server-side error.
  - **Future Birthdates**: Attempt to set a pet's birthday in the future and ensure validation blocks it.
  - **Deleting Shared Pets**: Delete a pet that is currently shared with another user; ensure the other user's app handles the deletion gracefully (e.g., reverting to a different pet or empty state).
  - **Maximum Pets**: Add a large number of pets (if there's a limit) to see how the UI handles scrolling and context switching.
  - **Soft Delete Verification**: After deleting a pet, verify the pet's `is_active` is set to `false` (not hard-deleted). Confirm no associated data (weight logs, activities, timeline events) is destroyed, and the pet no longer appears in the pet list.
  - **Shared Pets in Pet List**: Accept a pet share invitation. Verify the shared pet appears in the pet list alongside owned pets and the user can interact with shared pet data according to their permissions.
  - **Optimistic Update Rollback**: Add a new pet while offline or during a network error. Verify the pet appears immediately in the UI with optimistic state. When the server request fails, verify the optimistic entry is rolled back and an error toast is shown. _(Frontend: `PetContext.addPetOptimistic()`)_
  - **Presigned URL Expiration**: View a pet's photo. Wait longer than 1 hour (the presigned URL TTL). Attempt to view the photo again. Verify the app requests a new presigned URL rather than showing a broken image.
  - **Pet Name Max Length**: Attempt to create a pet with a name exceeding 100 characters. Verify validation blocks it.
  - **Weight Max Value**: Attempt to set a pet's weight to a value exceeding 100 kg. Verify validation blocks it.

## 4. Feature Dashboards (Health & Activity)

Dedicated tracking modules for the pet's well-being.

- **Scenarios**:
  1.  **Activity Tracking**: Log a new activity (e.g., walk, playtime). View the activity dashboard for aggregated stats and ensure the entry appears. _(Backend: `CreateActivityLogUseCase`, `GetPetActivityDashboardUseCase`)_
  2.  **Weight Management**: Add a weight entry. View the weight trend graph and check if weight alerts (loss/gain thresholds) trigger. _(Backend: `CreateWeightLogUseCase`, `AnalyzeWeightTrendUseCase`)_
  3.  **Litter Tracking**: Log a litter box visit (including stool consistency). View the litter analytics dashboard for changes. _(Backend: `CreateLitterLogUseCase`, `GetPetLitterAnalyticsUseCase`)_
  4.  **Medical & Vet Vault**: Upload a medical document and add a medical record (vaccination, condition). Verify successful file retrieval. _(Backend: `CreateMedicalRecordUseCase`, `GetPresignedViewUrlUseCase`)_
  5.  **Microchip Info**: Add and edit microchip details for a pet. _(Backend: `CreateOrUpdateMicrochipUseCase`)_
  6.  **Activity Streaks**: Log activities on consecutive days. Navigate to the activity dashboard. Verify the streak counter increments correctly. Skip a day and verify the streak resets. _(Backend: `ActivityRepository.getActivityStreak()`)_
  7.  **Daily Activity Goal Progress**: Verify the dashboard shows progress toward the daily activity goal (default 30 minutes). Log an activity and verify the progress percentage updates. _(Hook: `useActivityStats`)_
  8.  **Weekly Activity Breakdown**: View the activity dashboard's weekly breakdown. Verify it shows activity minutes per day for the current week, broken down by intensity level. _(Hook: `useWeeklyActivityBreakdown`)_
  9.  **Medical Record Types**: Create medical records for each of the 7 types: vaccine, allergy, condition, procedure, medication, note, checkup. Verify each type accepts its specific metadata (e.g., medication requires dosage/frequency; vaccine accepts clinic name and next due date). _(Schema: `createMedicalRecordSchema`)_
  10. **Medical Record Statuses**: Create records with each status: active, resolved, chronic, completed. Verify each status is accepted and renders correctly in the UI.

- **Edge Cases**:
  - **Invalid Data Entry**: Enter negative numbers, 0, or absurdly high numbers for weight and activity duration.
  - **Out of Order Logs**: Add history retrospectively (e.g., a weight log from 3 months ago) and ensure graphs update correctly without breaking timelines.
  - **Missing Fields**: Attempt to save records without required fields selected (e.g., submitting a litter log without stool consistency, or an activity with no type).
  - **Activity Duration Max**: Attempt to log an activity with duration exceeding 1440 minutes (24 hours). Verify validation blocks it.
  - **Duration Rounding**: Log a timed activity that results in a fractional minute (e.g., 73 seconds = 1.2167 min). Verify the duration is rounded to 2 decimal places.
  - **Intensity Multiplier Correctness**: Log activities at each intensity level. Verify the human-equivalent calculation correctly applies: low = 2x, medium = 3x, high = 4x multiplier on duration minutes. _(Utility: `utils/activityUtils.ts`)_
  - **Litter Waste Type Required**: Attempt to log a litter entry without selecting `waste_type` (urine/feces/both). Verify validation blocks it. Confirm `consistency` and `color` are optional and can be omitted.
  - **Litter Date Range Filtering**: View litter analytics. Verify the server correctly filters by `startDate` and `endDate` query parameters with a 30-day default window. _(Backend: `LitterRepository.findByPetIdAndDateRange()`)_
  - **Medical Document Upload**: Upload a document (S3 file) and attach it to a medical record via `document_file_key` in metadata. Verify the document is retrievable via presigned URL.
  - **Deleting Medical Clears Timeline**: Delete a medical record that was posted to the timeline (e.g., a vaccination with `post_to_timeline: true`). Verify the associated timeline event is also deleted. _(Backend: `DeleteMedicalRecordUseCase`)_

## 5. Timeline & Social/Sharing

Viewing the history and sharing pet access with family members.

- **Scenarios**:
  1.  **Timeline Feed**: Verify that standard events (weight logged, activity, medical) populate the timeline automatically in chronological order. _(Backend: `GetPetTimelineUseCase`)_
  2.  **Custom Timeline Event**: Create a manual post with a photo and text. Edit and delete the post.
  3.  **Multiple Media Upload**: Create a timeline event and attach multiple photos (up to 10). Verify all photos appear in the event and the `media_urls` array in metadata is populated correctly. _(Schema: `z.array(z.string()).max(10)`)_
  4.  **Manual vs Auto Event Types**: Verify that manual timeline creation restricts event types to: milestone, photo, note. Verify that auto-generated events (from weight logs, vaccines, activities, medical records) use the full type set. _(Schema: `manualTimelineEventTypeSchema` vs `timelineEventTypeSchema`)_
  5.  **Pet Sharing / Co-parenting**: Send an email invitation to a family member to share pet access. Accept the invitation on the second account. _(Backend: `CreatePetShareInvitationUseCase`, `AcceptPetShareUseCase`)_
  6.  **Revoke Access**: Revoke a shared user's access and verify they can no longer see the pet on their dashboard. _(Backend: `RevokePetShareUseCase`)_

- **Edge Cases**:
  - **Sharing with Unregistered Emails**: Share the pet with an email not yet registered in the app; ensure the invitation flow works once they sign up.
  - **Concurrent Editing**: Test what happens if two shared users attempt to edit the same pet profile or timeline event simultaneously.
  - **Live Revocation**: Revoke access for a user who currently has the app open and is viewing the shared pet. They should be gracefully redirected.
  - **Pagination/Infinite Scroll**: Scroll down quickly through a timeline with hundreds of events to test memory usage and pagination logic.
  - **Exceed Media Limit**: Attempt to attach more than 10 media items to a single timeline event. Verify validation blocks it.
  - **Milestone Metadata Flag**: Create a timeline event with type "milestone." Verify `metadata.is_milestone` is automatically set to `true` by the schema refine function.
  - **Re-Invitation After Rejection**: Share a pet with a user. Have them reject it. Re-send the invitation. Verify the system handles the re-invite correctly (upsert pattern changes status back to `pending`). _(Backend: `PetShareRepository.createInvitation()`)_
  - **Re-Invitation After Revocation**: Revoke a user's access. Re-invite them. Verify the invitation workflow restarts (status goes back to `pending`).
  - **Sharing State Machine**: Verify the full state transitions: `pending` -> `accepted` (user accepts), `pending` -> `rejected` (user rejects), `accepted` -> `revoked` (owner revokes), `rejected`/`revoked` -> `pending` (re-invite).
  - **Shared User Access Scope**: As a shared user, verify which data is accessible. At the RLS level, `activity_logs` and `pet_skills` have explicit shared-user policies. Other data (weight, medical, litter, timeline) is accessible via API access checks.

## 6. Task Management & Notifications

Reminders for feeding, medication, and care.

- **Scenarios**:
  1.  **Create Task**: Schedule a recurring or one-off task (e.g., daily medication) with push notifications enabled. _(Backend: `CreateTaskUseCase`)_
  2.  **Complete Task**: Mark a task as done and verify it moves to the completed state and updates the pet's timeline. _(Backend: `CompleteTaskUseCase`)_
  3.  **Un-complete Task**: Mark a task as done, then tap it again to undo the completion. Verify the task completion is deleted (`DeleteTaskCompletionUseCase`) and the task returns to its pending or overdue state. _(Backend: `DeleteTaskCompletionUseCase`)_
  4.  **Push Notifications**: Test receiving a push notification for a task reminder when the app is in the background and foreground. Tap the notification to verify deep linking: `task_reminder` and `task_assigned` notifications should navigate to the **Tasks tab**; `pet_share_invitation` notifications should navigate to `/pets/invitations`. _(Backend: `NotificationService`)_
  5.  **Notification Center**: View, read, and delete in-app notifications. _(Backend: `GetNotificationsUseCase`)_
  6.  **Edit Task**: Navigate to an existing task and edit its name, frequency, period, or reminder times. Verify changes persist. _(Frontend: `app/tasks/[id]/edit.tsx`)_
  7.  **Task Completion History**: View the completion history for a task. Verify it shows all past completions with dates, notes, and the completing user's name. _(Frontend: `app/tasks/[id]/history.tsx`)_
  8.  **Task Assignment**: Create a task and assign it to a shared user. Verify the assigned user receives a `task_assigned` notification. _(Backend: `CreateTaskUseCase`, `NotificationService`)_
  9.  **Shared User Completes Task**: As a shared user, complete a task assigned to them. Verify the completion is recorded with their user ID.
  10. **Realtime Notifications**: Verify notifications arrive in real-time via Supabase Realtime (`user:{userId}` channel). Open the notification center while a sharing action is performed on another device. Verify the notification appears without polling or manual refresh.

- **Edge Cases**:
  - **Past Scheduling**: Attempt to schedule a new one-off task for a date and time that has already passed.
  - **Timezone Changes**: Change the device's timezone while having pending tasks and verify notifications trigger at the correct local time or UTC equivalent as designed.
  - **Spam Clicking**: Rapidly tap the "Complete Task" button (or un-complete it) multiple times to check for double-submissions or crashes. The `completingIds` guard should debounce repeated taps in both directions.
  - **Permission Denial**: Deny push notification permissions upon first prompt and ensure the app still functions, providing in-app notifications or reminders to enable them in settings.
  - **Reminder Time Format**: Attempt to create a task with invalid reminder times (e.g., "25:00" or "abc"). Verify validation blocks it (valid format: `HH:MM`, 24-hour clock). _(Schema: `z.string().regex(/^([0-1]?[0-9]|2[0-3]):[0-5][0-9]$/)`)_
  - **Task Period Recurrence**: Create tasks with each period type (day, week, month). Verify the overdue calculation correctly considers the period and `times_per_period` to determine when a task becomes overdue.
  - **Self-Assignment Notification Skip**: Assign a task to yourself. Verify no `task_assigned` notification is generated (the system skips self-assignment notifications).
  - **Non-Blocking Notification Delivery**: Trigger an action that sends a notification (e.g., share a pet). Verify the main action succeeds even if the notification delivery fails (errors are logged, not thrown).
  - **Notification Types Coverage**: Trigger each notification type and verify correct rendering: `pet_share_invitation`, `pet_share_accepted`, `pet_share_rejected`, `pet_share_revoked`, `task_assigned`.
  - **Realtime Connection Drop**: Disable and re-enable the network while the app is open. Verify the Supabase Realtime connection reconnects and notifications resume.
  - **Cold-Start Notification Routing**: Force-kill the app. Receive a push notification while the app is closed. Tap it to launch the app. Verify `getLastNotificationResponse()` is read on mount and routing is correct: `task_reminder`/`task_assigned` → Tasks tab, `pet_share_invitation` → `/pets/invitations`. _(Frontend: `hooks/useNotifications.ts`)_

## 7. Profile & Settings

User account management.

- **Scenarios**:
  1.  **Edit Profile**: Update user details (name, preferences). _(Backend: `UpdateProfileUseCase`)_
  2.  **Change Password**: Update the account password from settings while logged in. Verify validation feedback. _(Frontend: `change-password.tsx`)_
  3.  **App Permissions**: Test scenarios where camera or photo library permissions are denied (during pet photo upload). When the photo library permission is denied, the app prompts the user to open device Settings. Verify the alert appears and tapping it opens the iOS/Android Settings app. _(Frontend: photo library permission redirect added in `585a140`)_
  4.  **Logout**: Log out of the app and verify the auth token is cleared, protecting routes from back-navigation.

- **Edge Cases**:
  - **Interrupting Logout**: Force close the app exactly while logging out and verify the state upon reopening (user should be fully logged out).
  - **Settings Persistence**: Go offline, change local preferences (e.g., dark mode or measurement units), and ensure they persist without backend syncing.
  - **Changing Permissions Locally**: Enable camera permissions, put the app in the background, manually disable the permission in iOS/Android settings, and reopen the app directly into the photo upload view.
  - **Dark Mode Persistence**: Change the theme to dark mode, force-kill and relaunch the app. Verify the theme preference persists. _(Note: `ThemeContext` defaults to `'light'` on init -- verify if persistence is implemented or document as a known limitation.)_

## 8. Activity Timer Flow

Full timer pipeline: setup (type/intensity/skill selection) → stopwatch (pause/resume) → manual confirmation → optional timeline post with photo.

- **Scenarios**:
  1.  **Timer Happy Path**: Navigate to Activity > Setup. Select an activity type and intensity. Tap "Start Timer." Verify the stopwatch begins at 00:00 and counts upward. Pause, verify it stops. Resume, verify it continues from where it left off. Tap "Finish" and verify navigation to the manual confirmation screen with the correct duration pre-filled. _(Frontend: `app/(dashboards)/activity/add/setup.tsx` → `app/activity/timer.tsx` → `app/activity/manual.tsx`)_
  2.  **Timer Background Persistence**: Start a timer, then background the app completely for 2+ minutes. Reopen the app. Verify the timer recalculates the elapsed time correctly (it stores `startedAt` timestamp in SecureStore and recomputes on foreground). _(Frontend: `contexts/TimerContext.tsx`)_
  3.  **Timer App Kill Persistence**: Start a timer, then force-kill the app. Relaunch. Verify the timer state is restored from SecureStore and the elapsed time accounts for the time the app was killed.
  4.  **Activity Post Creation**: After finishing a timed activity, verify the post screen shows an `ActivitySummaryCard` with duration and intensity. Add a title, notes, and optional photo. Toggle "Visible on Timeline" on. Save and verify the activity log AND timeline event are both created. _(Frontend: `app/activity/post.tsx`)_
  5.  **Skip Post**: On the post screen, tap "Skip" instead of "Save." Verify the activity is logged (appears in activity dashboard) but no timeline event is created.
  6.  **Manual Entry (No Timer)**: Navigate directly to the manual activity entry screen. Select activity type, choose a quick-duration pill (5, 15, 30, 45, 60 min) or type a custom duration. Select intensity and date/time. Save. Verify the activity appears in the dashboard. _(Frontend: `app/activity/manual.tsx`)_

- **Edge Cases**:
  - **Stale Timer Discard**: Start a timer. Force-kill the app. Relaunch the app more than 24 hours later. Verify the timer is **not** restored (stale state is discarded) and the user lands on the activity setup screen, not a running timer with a massive elapsed time. _(Frontend: `contexts/TimerContext.tsx` — timers older than 24 hours are dropped on restore)_
  - **Finish at Zero Seconds**: The "Finish" button should be disabled when `elapsedSeconds === 0`. Verify the button remains disabled until the timer has run for at least 1 second.
  - **Missing Route Params**: Navigate to `/activity/timer` without `activityType` or `intensityLevel` params. Verify the screen handles this gracefully (redirect back to setup or show an error).
  - **Multiple Pause/Resume Cycles**: Pause and resume the timer 5+ times. Verify the total elapsed time is accurate and paused durations are excluded (the context tracks `totalPausedTime`).
  - **Empty Post Title**: On the post screen, clear the title field. Verify the "Save" button becomes disabled.
  - **Human Equivalent Display**: Verify the post screen shows the correct human-equivalent activity message. Low intensity = 2x, medium = 3x, high = 4x multiplier on duration. _(Utility: `utils/activityUtils.ts`)_
  - **App Store Review Prompt**: After logging the 3rd activity entry, verify the system triggers `StoreReview.requestReview()`. _(Utility: `lib/entryTracker.ts`)_

## 9. Pet Skills / Training

Pet skills are tracked entities tied to training-type activities. Each pet can have named skills (e.g., "Sit," "Come") with unique constraints and goal tracking.

- **Scenarios**:
  1.  **Create a New Skill**: On the activity setup screen, select "Training" as the activity type. The skill selector should appear. Tap "+ Add New Skill," enter a name, and tap "Add." Verify the skill appears in the skill list. _(Backend: `CreatePetSkillUseCase`)_
  2.  **Select Existing Skill**: After creating skills, verify they appear as selectable buttons on the setup screen. Select one and start a timed activity. Verify the skill name is passed through the timer to the manual/post screens.
  3.  **Training Requires Skill**: With "Training" selected, verify the "Start Timer" button is disabled until a skill is selected.
  4.  **Skills with Last Practiced**: View the skills list for a pet. After logging a training activity for a skill, verify the "last practiced" date updates and total minutes accumulate. _(Hook: `useSkillsWithLastPracticed`)_

- **Edge Cases**:
  - **Duplicate Skill Name**: Attempt to create a skill with the same name as an existing one for the same pet. Verify an inline warning appears directly in the `SkillManagementModal` UI before the server call is made. The UNIQUE constraint `(pet_id, skill_name)` acts as the backend safety net.
  - **Switching Away from Training**: Select "Training," choose a skill, then switch activity type to "Play." Verify the skill name is cleared and the skill section hides.
  - **Empty Skill Name**: Attempt to add a skill with an empty or whitespace-only name. Verify it is blocked.

## 10. Vet Vault / Health Reports / Vet Sharing

Token-based sharing of health reports with veterinarians. This flow allows report generation, sharing via a unique URL, vet access without authentication, and bidirectional note exchange.

- **Scenarios**:
  1.  **Generate Health Report**: Navigate to the Vet Vault dashboard. Generate a health report for the selected pet. Verify it aggregates pet info, timeline events, and litter log trends. _(Frontend: `app/(dashboards)/vet-vault/index.tsx`, Backend: DB function `fetch_pet_history()`)_
  2.  **Share Report via Token**: Share the generated report. Verify a unique token URL is created with an expiration date. _(Backend: `report_shares` table with `token_hash` and `expires_at`)_
  3.  **Vet Views Report (No Auth)**: Open the share URL in a browser (no login required). Verify the HTML page renders with pet information, timeline events, litter log trends, existing vet notes, and a form to add new notes. _(Backend: `GET /api/vet/share/:token`)_
  4.  **Vet Adds Note**: On the vet report page, fill in a note and optionally an author name. Submit. Verify the note appears in the notes list on page reload. _(Backend: `POST /api/vet/notes`)_
  5.  **Owner Views Vet Notes**: Back in the app, verify the owner can see vet notes marked as `visible_to_owner: true`. Verify notes with `visible_to_owner: false` are hidden from the owner.

- **Edge Cases**:
  - **Expired Token**: Attempt to access a report share URL after its `expires_at` date has passed. Verify a 404 or appropriate "expired" message is returned.
  - **Invalid Token**: Access `/api/vet/share/invalid-token-here`. Verify a 404 "Report not found" response.
  - **Missing Required Fields**: POST to `/api/vet/notes` without `token` or `note`. Verify a 400 error with "Missing required fields."
  - **Default Author Name**: Submit a vet note without providing an author name. Verify it defaults to "Vet."
  - **Visible to Owner Flag**: Add a note with `visible_to_owner: false`. Verify the owner cannot see it in-app, but it still appears on the vet's HTML report page.

## 11. Weight Alerts & Trend Analysis

The weight system includes an age-aware alert engine that analyzes weight trends across multiple time periods and generates contextualized alerts based on the pet's life stage (kitten, junior, adult).

- **Scenarios**:
  1.  **Rapid Weight Loss Alert (RED)**: Log weight data showing a 3%+ drop within 7 days. Verify a RED severity alert is created with an appropriate message (e.g., "Sudden weight drop. This warrants a vet's attention."). _(Backend: `WeightTrendEngine.analyzeTrends()`)_
  2.  **Significant Weight Loss Alert (AMBER)**: Log weight data showing a 5%+ drop within 30 days. Verify an AMBER alert is generated (only if no rapid loss alert already exists for the same data).
  3.  **Steady Weight Gain Alert (AMBER)**: Log weight data showing 5%+ gain over 60 days for an adult cat. Verify an AMBER alert with "Consider checking calorie intake" message.
  4.  **Age-Aware Alert Suppression**: For a kitten (<12 months), log steady weight gain within expected breed range. Verify NO gain alert is generated (gain is expected for growing kittens; only alerts if >15% above breed standard). _(Backend: `shouldAlertForGain()`)_
  5.  **Humanized Weight Comparison**: Log a weight change. Verify the human-equivalent comparison message is correct (maps pet % change to a 70kg human baseline). Verify breed-specific and age-specific contextual messages appear.
  6.  **Weight Trend Stats**: View the weight analytics screen. Verify trend statistics are shown for 3, 7, 14, 30, 60, and 90 day periods with contextual messages. _(Backend: `calculateTrendStats()`, Frontend: `app/(dashboards)/weight/index.tsx`)_
  7.  **Alert Dismissal**: View an active weight alert. Dismiss it. Verify it is marked as inactive (`dismissed_at` set) and no longer appears in the UI.
  8.  **Expected Weight Curve**: For a pet with a recognized breed and birthdate, verify the weight chart displays an expected breed weight curve alongside actual weight data. _(Backend: `generateExpectedWeightCurve()`)_

- **Edge Cases**:
  - **No Breed Data**: Log weights for a pet without a breed set. Verify humanized messages fall back to the simple format ("Like a human gaining/losing X kg") without breed comparison.
  - **No Birthdate**: For a pet without a birthdate, verify the system defaults to treating it as an adult for alert purposes.
  - **Daily Weight Averaging**: Log two weight entries on the same day (e.g., 4.5kg and 4.7kg). Verify the chart displays the average (4.6kg) for that day. _(Backend: `calculateDailyAverages()`)_
  - **30% Tolerance Window**: For trend stats with sparse data (e.g., monthly logging), verify the system finds comparison points within the 30% tolerance window around the target date rather than returning no data.
  - **Weight Historical View**: Navigate to the weight historical screen and verify all past weight logs are displayed correctly. _(Frontend: `app/(dashboards)/weight/historical.tsx`)_

## 12. Health Insights

An aggregate health scoring screen that combines multiple data sources into a health pulse view for each pet. **Not used at the moment, can skip**

- **Scenarios**:
  1.  **View Health Insights**: Navigate to the pet detail screen and open Health Insights. Verify it shows a health pulse score composed of factor cards (activity, task adherence, correlations). _(Frontend: `app/pet/[id]/health-insights.tsx`)_
  2.  **Activity Insight Card**: Verify the activity insight card reflects recent activity data (daily totals, streaks, goal progress) for the pet.
  3.  **Task Adherence Card**: Verify the task adherence card shows how consistently scheduled tasks have been completed.

- **Edge Cases**:
  - **Insufficient Data**: View health insights for a pet with no logged data. Verify graceful empty states with suggestions to start logging data.
  - **Pull to Refresh**: Pull to refresh the health insights screen. Verify data reloads correctly and the loading indicator dismisses.

## 13. Dark Mode / Theme

The app supports light, dark, and auto theme modes.

- **Scenarios**:
  1.  **Toggle Dark Mode**: In settings/profile, switch to dark mode. Verify all screens use dark background colors and light text. Switch back to light mode and verify reversal. _(Frontend: `contexts/ThemeContext.tsx`)_
  2.  **Auto Mode**: Set theme to "auto." Toggle the device system appearance between light and dark. Verify the app follows the system setting.
  3.  **Theme Consistency**: While in dark mode, navigate through all major screens (dashboard, pet detail, activity, weight, litter, timeline, tasks, profile). Verify there are no light-on-light or dark-on-dark text/background contrast issues.

- **Edge Cases**:
  - **Onboarding in Dark Mode**: Complete the onboarding flow in dark mode. Verify all onboarding screens render correctly with proper contrast.
  - **Theme During Modals**: Open modals and bottom sheets in dark mode (e.g., date picker, breed selector, image picker). Verify they respect the current theme.

## 14. End-to-End (E2E) User Flows

These flows are designed for manual testing to minimize context switching. Follow these step-by-step to test the app's holistic experience while hitting key edge cases along the way.

### E2E Flow 1: New User to Active Pet Parent

**Goal**: Test the complete new user journey, empty states, and primary data entry.

1. **Fresh Start & Network Edge Case**: Launch the app. Disable internet connection, attempt to create an account, verify error state.
2. **Registration**: Reconnect internet. Create a new account with a unique email. Try submitting the form with emojis in the name field (Edge Case).
3. **Onboarding State Persistence**: Begin the onboarding flow. Background the app completely, reopen it (Edge Case). Ensure you resume where you left off. Complete the flow. At least one interest required
4. **Empty Dashboard**: Land on the main dashboard. Verify empty states ("No pets yet") and the prompt to add a pet. Tab quickly between tabs to check for rendering issues (Edge Case).
5. **Create Pet**: Tap the action to create a pet. Add a large photo (>10MB if possible to test Edge Case), name, breed, and a birthdate in the future (verify validation blocks future date). Save with valid data.
6. **Log Core Data & Boundaries**:
   - Navigate to the Health tab. Attempt to log a negative weight (Edge Case). Correct it and save.
   - Navigate to the Activity tab and log a Playtime or Walk with an absurdly high duration (Edge Case).
   - Add a Litter Box log (if applicable) without selecting a stool consistency (verify validation).
7. **Verify Aggregations**: Check the Dashboard, Timeline, and Pet Profile to ensure the newly added valid data appears in all appropriate places.

### E2E Flow 2: Daily Management & Tasks

**Goal**: Test the day-to-day usage of the app for an existing user/pet.

1. **Create Task (Past & Present)**: Go to Tasks. Attempt to create a one-off task scheduled for yesterday (Edge Case - should be blocked or warned). Then, create a valid recurring task 2 minutes from now, enabling notifications.
2. **Background App**: Minimize the app to the home screen and wait to receive the push notification. While waiting, change the device timezone (Edge Case) to see if it still fires correctly.
3. **Deep Link / Open**: Tap the notification to open the app (should navigate accordingly).
4. **Complete Task (Spam Check)**: Rapidly tap the "Complete Task" button multiple times (Edge Case: Spam Clicking) to check for crashes or double entries. Verify it moves to completed.
5. **Upload Medical Record**: Go to the Pet Profile -> Medical History. Upload a document or photo for a past vaccination.
6. **Edit Pet & Permissions**: Edit the pet's profile. Revoke camera permissions locally in iOS/Android settings (Edge Case), and attempt to change the photo to verify graceful fallback.
7. **Add Custom Timeline Event**: Go to Timeline, add a photo and caption. Scroll rapidly if there are many events to check pagination/memory (Edge Case).

### E2E Flow 3: Co-Parenting & Sharing

**Goal**: Test the multi-user sharing functionalities and real-time syncing.

1. **Invite Unregistered User**: Go to Pet Profile -> Share. Send an invite to an email address _not_ yet registered in the app (Edge Case).
2. **Switch Context**: Log out. If possible, force close the app right as you tap logout (Edge Case: Interrupting Logout).
3. **Second User Registration**: Sign up using that second test email address you just invited.
4. **Accept Invite**: Check notifications or sharing dashboard to accept the pending pet invite.
5. **Concurrent Editing (Edge Case)**: On a second device/simulator (logged in as Owner), open the Edit Pet screen. Do the same as the Second User. Have both try to save different names at the same time to see how the system handles it.
6. **Collaborative Action**: As the second user, log a new activity retrospectively, like a weight from 3 months ago (Edge Case: Out of Order Logs).
7. **Verify Sync**: Switch back to Owner view. Check that the retrospective log appears correctly on graphs and timelines without breaking ordering.
8. **Live Revocation (Edge Case)**: With the Second User actively viewing the Pet Dashboard, use the Owner account to revoke their access. Verify the Second User is gracefully kicked out to an empty state or Pet Switcher.

### E2E Flow 4: Activity Timer Lifecycle

**Goal**: Test the robustness of the activity timer across various app states and ensure correct activity posting.

1. **Setup & Start**: Navigate to Activity > Setup. Select an activity type and intensity. Tap "Start Timer." Verify the stopwatch begins at 00:00.
2. **Pause & Background (Edge Case)**: Pause the timer. Put the app in the background for at least 2 minutes. Reopen the app. Verify the timer state is still paused and the elapsed time has not incorrectly increased.
3. **Resume & App Kill (Edge Case)**: Resume the timer. Force-kill the app. Relaunch it. Verify the timer state is restored correctly from persistence and accounts for the time the app was killed.
4. **Finish at Zero (Edge Case)**: Before the timer reaches 1 second, attempt to tap "Finish" (it should be disabled). Once past 1 second, tap "Finish".
5. **Activity Post Creation**: On the manual confirmation screen, toggle "Visible on Timeline" on, skip adding a title (Edge Case - Save should be disabled), then add a title and optionally a photo. Tap "Save".
6. **Verify Dashboards**: Verify the logged activity appears on the Activity Dashboard, the Daily Activity Goal progress updates, and a corresponding event appears on the Timeline.

### E2E Flow 5: Subscription Lifecycle

**Goal**: Test the end-to-end subscription and trial behavior, including expiration and restoration.

1. **New Account & Trial**: Register a new account (using a sandbox test account). Complete onboarding. Verify the onboarding paywall shows "Start your 14-day free trial" and start the trial.
2. **Trial Monitoring**: Verify the app reflects the active trial state and `trialDaysLeft` displays correctly. (ignore for now)
3. **Active Use & Expiration (Edge Case)**: Use the app while simulating the subscription expiring in RevenueCat/Apple Sandbox. The active route guard should detect the change while you navigate. (ignore for now)
4. **Paywall Redirect**: Verify the app forcefully redirects you to the main paywall, which now shows "Your Subscription Has Expired" messaging. (ignore for now)
5. **Restore Purchases (Edge Case)**: Tap "Restore Purchases". Verify the action completes but access is denied since there is no active entitlement.
6. **Cancel Purchase (Edge Case)**: Initiate a subscription purchase, but cancel the native iOS/Android sheet. Verify the app handles this gracefully without crashing.
7. **Successful Purchase**: Complete a new subscription purchase. Verify app access is restored immediately.

### E2E Flow 6: Vet Sharing & Health Report (ignore for now)

**Goal**: Test the generation and external sharing of pet health reports.

1. **Generate Report**: With a pet that has medical and activity data, navigate to the Vet Vault dashboard and generate a health report.
2. **Share via Token**: Share the report and retrieve the generated token URL.
3. **Vet View (Unauthenticated)**: Open the share URL in an external mobile or desktop browser (no app login required). Verify the HTML page renders correctly with the pet's history.
4. **Add Vet Note**: Use the web form to add a vet note assigned to a default author name (leave name blank to test default).
5. **Invisible Note (Edge Case)**: Add a second vet note but set `visible_to_owner: false`.
6. **Owner Verification**: Return to the app as the pet owner. Verify only the first note (visible) appears in the Vet Vault, while the invisible note remains hidden.
7. **Expired Token (Edge Case)**: Attempt to access the report URL after the expiration time has passed (or manually expire it in the DB). Verify access is denied.

### E2E Flow 7: Weight Alert & Training Skill Lifecycle

**Goal**: Test the weight trend engine and training skill interactions.

1. **Add Pet & Initial Weight**: Ensure the pet is marked as an Adult and has a specific breed assigned. Log an initial weight.
2. **Trigger Weight Alert**: Log a new weight entry that reflects a >3% drop within 7 days. (ignore for now)
3. **Verify Alert**: Verify a RED severity weight alert is generated advising vet attention. (ignore for now)
4. **Dismiss Alert**: View and dismiss the alert. Verify it no longer appears in the UI.(ignore for now)
5. **Create Training Skill**: Navigate to Activity Setup, select "Training", and create a new skill (e.g., "Sit").
6. **Duplicate Skill (Edge Case)**: Attempt to create another skill with the exact same name for this pet. Verify the resulting error is handled gracefully.
7. **Train & Verify**: Select the valid skill, start a timed training session, finish it, and save. Go to the pet's skill list and verify the "last practiced" date and total minutes have correctly updated.
