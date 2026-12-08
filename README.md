# AlertMe account deletion website

## Files
- `index.html` — page content and the Google Forms request link
- `style.css` — responsive AlertMe-inspired styling
- `script.js` — sets the current year in the footer

## Run locally
Open `index.html` in a browser. No build step or dependencies are required.

## Deploy to Vercel
1. Create a new GitHub repository and upload these three files to its root.
2. In Vercel, select **Add New → Project** and import that repository.
3. Framework Preset: **Other**.
4. Build Command: leave blank.
5. Output Directory: leave blank (or use `.` if Vercel requires a value).
6. Deploy.
7. Open the deployed HTTPS URL in an incognito window and test the deletion-request link.

## Important before Play Store submission
The Google Form is a request intake channel, not automatic account deletion. You must monitor responses, verify that the requester owns the AlertMe account, and actually process valid requests. Do not claim a processing deadline or retention policy until you have established and can meet one. The form currently asks for an account email and sign-in method; do not ask users for passwords.

The page describes the app data categories currently known in AlertMe: account, reminders, bucket goals, habits, habit entries, and collection items. Update the page if the app stores additional account-linked data.
