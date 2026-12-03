# IronLog — iPhone Workout & Bodyweight Tracker

A lightweight Progressive Web App (PWA) for logging body weight and workout sets. Built to be hosted free with GitHub Pages.

## Features
- Body-weight entries and trend chart
- Workout logging by day from the included 6-day powerbuilding split
- Per-set weight (lb) and rep tracking
- Workout history and basic training stats
- JSON export/import backup
- Offline caching after first visit

## Important data note
The app stores records in the browser's local storage on the device. It does not automatically sync between devices, browsers, or GitHub. Export a backup regularly.

## Publish with GitHub Pages (beginner steps)

1. On your iPhone or computer, sign in at https://github.com/.
2. Create a new repository:
   - Tap the **+** button, then **New repository**.
   - Repository name: `ironlog`
   - Choose **Public** (easiest for free GitHub Pages).
   - Check **Add a README file** if offered, then create the repository.
3. Upload the app files:
   - Open the new `ironlog` repository.
   - Choose **Add file → Upload files**.
   - Upload `index.html`, `manifest.json`, `sw.js`, `icon.svg`, and `icon.png` from this project.
   - Commit the changes to the `main` branch.
4. Turn on GitHub Pages:
   - Open the repository **Settings**.
   - Find **Pages** in the left menu (on mobile, scroll down or use the settings menu).
   - Under **Build and deployment**, choose **Deploy from a branch**.
   - Branch: `main`; folder: `/ (root)`.
   - Tap **Save**.
5. Wait a minute or two. GitHub will show your site address, usually:
   `https://YOUR-USERNAME.github.io/ironlog/`
6. Open that address in **Safari on your iPhone**.
7. Install it:
   - Tap Safari's **Share** button (square with arrow).
   - Scroll and choose **Add to Home Screen**.
   - Name it `IronLog`, then tap **Add**.
8. Open IronLog from your Home Screen and start recording.

## How to use
- **Log:** choose Push A, Pull A, Legs A, Push B, Pull B, or Legs B. Enter actual weight and reps for each set. Save the session.
- **Weight:** enter your body weight and date, then save.
- **History:** expand a workout to inspect each logged set.
- **Plan:** view the preloaded exercises and prescribed set/rep-goal/rest details.
- **Backup:** use Settings → Export backup. Keep the downloaded JSON somewhere safe.

## Notes about the supplied program
Exercise names, set counts, rep goals, rest periods, and the AMQRAP/20%-less-weight note were transcribed from the user's supplied one-page 6-Day Powerbuilding Split PDF. The PDF describes it as an intermediate 12-week plan, six days per week, with 45–60 minute sessions. The app treats the listed rep goals as the program's stated **total rep goals**, and lets you log the actual reps completed per set.
