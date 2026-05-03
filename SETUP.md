# Debate Coach Quiz - Setup & Deployment Guide

## Option 1: With Score Tracking (Recommended)

### Step 1: Create Firebase Project
1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click "Create a project"
3. Name: `debate-coach`
4. Disable Google Analytics (optional)
5. Click "Create project"

### Step 2: Set Up Realtime Database
1. In Firebase Console, go to **Build** → **Realtime Database**
2. Click "Create Database"
3. Select **Start in test mode** (for now)
4. Choose a location (closest to you is fine)
5. Click "Enable"

### Step 3: Update Quiz File with Firebase Config
1. In Firebase Console, go to **Project Settings** (gear icon)
2. Scroll down to "Your apps" section
3. Click the `</>` (web) icon
4. Copy the Firebase config object (it will look like):
```javascript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "your-project.firebaseapp.com",
  databaseURL: "https://your-project-default-rtdb.firebaseio.com",
  projectId: "your-project",
  storageBucket: "your-project.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abc123def456"
};
```

5. Open `debate_coach_quiz.html` in a text editor
6. Find the line `// CONFIG HERE` (around line 600 in the script section)
7. Add this code right before `initializeFirebase()`:
```html
<script>
    const firebaseConfig = {
        // Paste your config here
    };
</script>
```

### Step 4: Deploy to GitHub Pages or Vercel

**Option A: GitHub Pages (Free, automatic)**
```bash
git add debate_coach_quiz.html
git commit -m "Add Firebase configuration"
git push
```
Then enable GitHub Pages in your repo settings.
Your link: `https://thechromozonedimingu-star.github.io/debate-coach/debate_coach_quiz.html`

**Option B: Vercel (Free, recommended)**
- Go to [vercel.com](https://vercel.com)
- Click "Import Project"
- Select your GitHub repo
- Deploy
- Get instant live link

### Step 5: View Student Scores
Open `admin_dashboard.html` in your browser to see:
- Student names
- Scores & percentages
- Timestamps
- Individual answers

---

## Option 2: Simple Deployment (No Score Tracking)

If you just want to share the quiz without tracking:

### GitHub Pages Setup
```bash
cd /workspaces/debate-coach
git add debate_coach_quiz.html
git commit -m "Add debate coach quiz"
git push
```

Then in your GitHub repo:
1. Settings → Pages
2. Select `main` branch
3. Save

Your quiz is now live at:
`https://thechromozonedimingu-star.github.io/debate-coach/debate_coach_quiz.html`

---

## Sharing with Students

**For tracking scores:**
1. Share the quiz link
2. Students enter their name at the start
3. Their scores are automatically saved
4. You view results in the admin dashboard

**For basic sharing:**
1. Share the quiz link
2. Students take the quiz
3. They see their score at the end

---

## Firebase Security Rules (Optional)

After testing, update security rules to be more restrictive:

In Firebase Console → Realtime Database → Rules:
```json
{
  "rules": {
    "quiz_results": {
      ".write": true,
      ".read": "root.child('admin_key').val() === auth.uid"
    }
  }
}
```

This allows anyone to submit scores but only Admin can view all results.

---

## Troubleshooting

**Quiz loads but scores don't save:**
- Check Firebase config is correctly pasted
- Check browser console for errors (F12)
- Verify Realtime Database is enabled in Firebase

**Can't see admin dashboard:**
- Download `admin_dashboard.html` file
- Open it locally in your browser
- It reads directly from your Firebase database

**Getting CORS errors:**
- Add your domain to Firebase Console → Authentication → Sign-in method → Authorized domains
