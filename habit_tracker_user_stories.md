# Habit Tracker User Story

---

## 1. Login / Registration Page

### Account Registration
**Title:**  
_As a user, I want to register with my name, username, age, and country so that I can create an account and access the habit tracking features._  
**Acceptance Criteria:**  
1. Registration form includes input fields for name, username, age, and country.  
2. Submitting valid details creates a user profile and redirects to the login or home screen.  
3. Empty required fields trigger a validation message.  
**Priority:** High  
**Story Points:** 3  
**Notes:**  
- Credentials are not persisted in browser/local cache after logout; default credentials are used for subsequent logins due to lab security constraints.

### Account Login
**Title:**  
_As a user, I want to log in using my username and password so that I can access my account and track my habits._  
**Acceptance Criteria:**  
1. Login screen provides fields for username and password plus a Login button.  
2. Entering valid credentials authenticates the user and navigates to the Homepage.  
**Priority:** High  
**Story Points:** 2  
**Notes:**  
- Must support login with the configured default username and password.

### Error Feedback on Login
**Title:**  
_As a user, I want to receive a message if I enter the wrong username or password so that I know my login attempt was unsuccessful._  
**Acceptance Criteria:**  
1. Invalid credentials prevent navigation to the Homepage.  
2. A clear error message (e.g., SnackBar or inline text) is displayed explaining that the username or password is incorrect.  
**Priority:** High  
**Story Points:** 2  
**Notes:**  
- Ensure empty fields also trigger appropriate feedback.

---

## 2. Homepage

### View Welcome Message
**Title:**  
_As a user, I want to see a personalized welcome message with my name on the homepage, so that I feel recognized and can confirm I am logged into the correct account._  
**Acceptance Criteria:**  
1. Homepage header or top section displays a greeting containing the logged-in user's name (e.g., "Welcome, [Name]!").  
2. The displayed name dynamically updates if changed in the user profile.  
**Priority:** High  
**Story Points:** 1  
**Notes:**  
- Fallback to username if display name is unavailable.

### Display Weekly Progress
**Title:**  
_As a user, I want to see my daily progress for each habit on the homepage, so that I can easily monitor my progress._  
**Acceptance Criteria:**  
1. Active habits are listed on the homepage with interactive checkboxes or progress indicators for the current day/week.  
2. Toggling a habit immediately updates its completion status.  
**Priority:** High  
**Story Points:** 5  
**Notes:**  
- Each habit should reflect its assigned custom color.

### View Completed Habits
**Title:**  
_As a user, I want to see a section for completed habits on the homepage, so that I can track what I have already achieved._  
**Acceptance Criteria:**  
1. Homepage includes a dedicated section or list showing habits marked as completed.  
2. Completed habits move automatically into this section when checked off.  
**Priority:** Medium  
**Story Points:** 3  
**Notes:**  
- Users should still be able to uncheck a habit if marked complete by mistake.

---

## 3. Navigation Menu

### Access Menu Options
**Title:**  
_As a user, I want to access a menu with options for configuring my habits, viewing reports, editing my profile, and signing out, so that I can easily navigate to different parts of the app._  
**Acceptance Criteria:**  
1. A navigation drawer or menu icon is accessible from the main screens.  
2. Menu clearly displays links for Habits, Reports, Profile, Notifications, and Sign Out.  
**Priority:** High  
**Story Points:** 2  
**Notes:**  
- Use standard Flutter `Drawer` or `BottomNavigationBar` pattern.

### Navigate to Profile
**Title:**  
_As a user, I want to navigate to the profile page from the menu, so that I can view and edit my personal details._  
**Acceptance Criteria:**  
1. Tapping the "Profile" menu item navigates directly to the Profile screen.  
**Priority:** Medium  
**Story Points:** 1  
**Notes:**  
- Menu closes automatically upon navigation.

### Navigate to Habits Page
**Title:**  
_As a user, I want to access the habits page from the menu, so that I can configure and manage my habits._  
**Acceptance Criteria:**  
1. Tapping the "Habits" menu item opens the Habits management screen.  
**Priority:** High  
**Story Points:** 1  
**Notes:**  
- None.

### Sign Out from Menu
**Title:**  
_As a user, I want to sign out of my account using an option in the menu, so that I can securely log out when I'm finished using the app._  
**Acceptance Criteria:**  
1. Tapping "Sign Out" terminates the current user session.  
2. User is redirected back to the Login screen and cannot navigate back without logging in again.  
**Priority:** High  
**Story Points:** 2  
**Notes:**  
- Clear temporary session state on logout.

---

## 4. Profile Page

### View Personal Information
**Title:**  
_As a user, I want to view my saved name, username, age, and country on my profile page, so that I can see the details I provided during registration._  
**Acceptance Criteria:**  
1. Profile screen loads and displays the current user's name, username, age, and country.  
**Priority:** Medium  
**Story Points:** 2  
**Notes:**  
- Fields should be pre-filled with existing user data.

### Edit Personal Information
**Title:**  
_As a user, I want to update my name, username, age, and country on my profile page, so that I can keep my information up to date._  
**Acceptance Criteria:**  
1. Input fields on the profile screen allow editing of name, username, age, and country.  
2. Age field validates numeric input.  
**Priority:** Medium  
**Story Points:** 2  
**Notes:**  
- None.

### Save Updated Information
**Title:**  
_As a user, I want the changes I make to my profile to be saved, so that my updated details are stored and reflected throughout the app._  
**Acceptance Criteria:**  
1. Clicking a "Save" button persists the updated profile fields in app state / local storage.  
2. A confirmation message (e.g., SnackBar) notifies the user that changes were saved.  
**Priority:** Medium  
**Story Points:** 3  
**Notes:**  
- Use `shared_preferences` or local state management to keep data consistent across screens.

### Update Name in Header
**Title:**  
_As a user, I want my updated name to be displayed in the app's header after I change it in the profile, so that my changes are immediately visible._  
**Acceptance Criteria:**  
1. After saving a new name on the Profile page, returning to the Homepage shows the updated name in the welcome message immediately.  
**Priority:** Low  
**Story Points:** 2  
**Notes:**  
- Requires reactive state updates between Profile and Homepage.

---

## 5. Habits Page

### Add a New Habit
**Title:**  
_As a user, I want to add new habits on the habits configuration page so that I can manage and update my habits as needed._  
**Acceptance Criteria:**  
1. Users can enter a habit title/description and save it to their habit list.  
2. Newly added habits appear immediately on both the Habits page and the Homepage.  
**Priority:** High  
**Story Points:** 3  
**Notes:**  
- Prevent adding habits with empty titles.

### Delete a Habit
**Title:**  
_As a user, I want to delete existing habits so that I can keep my habits up to date._  
**Acceptance Criteria:**  
1. Each habit item provides a delete action (e.g., trash icon or swipe-to-delete).  
2. Deleting a habit removes it from the list and updates progress tracking accordingly.  
**Priority:** Medium  
**Story Points:** 2  
**Notes:**  
- Optional confirmation dialog before deletion.

### Personalize a Habit with Color
**Title:**  
_As a user, I want to assign a specific color to each habit to make it personal to me._  
**Acceptance Criteria:**  
1. Habit creation/editing includes a color picker or predefined color swatches.  
2. The selected color is saved and displayed as an accent/badge on the habit card.  
**Priority:** Low  
**Story Points:** 3  
**Notes:**  
- Provide a default color if the user does not select one.

---

## 6. Reports Page

### View Weekly Reports
**Title:**  
_As a user, I want to see a report of my weekly habit progress so that I can understand how well I am maintaining my habits._  
**Acceptance Criteria:**  
1. Reports page displays aggregated habit completion data for the current 7-day week.  
**Priority:** Medium  
**Story Points:** 3  
**Notes:**  
- Clearly label days of the week (Mon–Sun).

### Visualize Completed Habits
**Title:**  
_As a user, I want to see a chart of my completed habits for each day of the week so that I can quickly identify trends in my progress._  
**Acceptance Criteria:**  
1. A bar chart or visual graph displays the number/percentage of completed habits per day.  
2. Chart updates dynamically when habits are marked complete or incomplete.  
**Priority:** Medium  
**Story Points:** 5  
**Notes:**  
- Can be implemented using a Flutter charting package (e.g., `fl_chart`) or custom progress bars.

### View All Habits
**Title:**  
_As a user, I want to see both completed and incomplete habits in my report so that I have a comprehensive view of my habit tracking performance._  
**Acceptance Criteria:**  
1. Reports screen lists all tracked habits with clear visual distinction between completed and incomplete status.  
**Priority:** Low  
**Story Points:** 2  
**Notes:**  
- None.

---

## 7. Notifications Page

### Enable/Disable Notifications
**Title:**  
_As a user, I want to be able to enable or disable notifications for the app, so that I can choose whether or not to receive reminders for my habits._  
**Acceptance Criteria:**  
1. Notifications page features a master toggle switch to turn reminders on or off.  
2. Toggling off disables scheduled reminders and hides/disables granular notification options.  
**Priority:** Medium  
**Story Points:** 2  
**Notes:**  
- Persist toggle state locally.

### Add Habits for Notifications
**Title:**  
_As a user, I want to select specific habits to receive notifications for, so that I only get reminders for the habits I am actively working on._  
**Acceptance Criteria:**  
1. Users see a list of their created habits with checkboxes/switches to opt in or out of reminders per habit.  
**Priority:** Low  
**Story Points:** 3  
**Notes:**  
- Dynamically syncs with the user's current habit list.

### Set Notification Times
**Title:**  
_As a user, I want to have the option to receive notifications three times a day (morning, afternoon, evening) for all selected habits, so that I get timely reminders throughout the day to complete my habits._  
**Acceptance Criteria:**  
1. Users can select/toggle reminder slots for Morning, Afternoon, and Evening.  
2. Selected time preferences are saved and applied to all opted-in habits.  
**Priority:** Low  
**Story Points:** 3  
**Notes:**  
- Use `flutter_local_notifications` or mock scheduled alerts depending on target platform requirements.
