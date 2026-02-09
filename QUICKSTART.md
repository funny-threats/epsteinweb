# 🚀 QUICK START - Deploy to Vercel in 5 Minutes

## Prerequisites
- GitHub account
- Vercel account (free - sign up at vercel.com)

## Step-by-Step Deployment

### Step 1: Download the Files
Download all files in this folder to your computer.

### Step 2: Create GitHub Repository

```bash
# Open terminal in the project folder
cd path/to/epstein-investigation-board

# Initialize git
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit - Investigation Board"

# Create repository on GitHub (go to github.com/new)
# Then run these commands (replace YOUR-USERNAME and REPO-NAME):
git remote add origin https://github.com/YOUR-USERNAME/REPO-NAME.git
git branch -M main
git push -u origin main
```

### Step 3: Deploy on Vercel

**Option A: Web Interface (Easiest)**
1. Go to [vercel.com](https://vercel.com)
2. Click "Add New..." → "Project"
3. Click "Import" next to your GitHub repository
4. Click "Deploy" (don't change any settings!)
5. Wait 30 seconds
6. Your site is live! 🎉

**Option B: CLI (For Developers)**
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel

# Follow the prompts:
# - Link to existing project? N
# - What's your project's name? (press enter)
# - In which directory is your code located? (press enter)
# - Want to modify settings? N

# Done! Your site is deployed
```

## Step 4: Test Your Site

Visit your deployed URL (Vercel will show it):
- Example: `https://your-project.vercel.app`

Try searching for:
- "Bill Clinton"
- "Donald Trump"  
- "Bill Gates"
- "Prince Andrew"
- Or any public figure name!

## How AI Search Works

The site uses Claude AI to search in real-time:
1. Enter any name
2. AI searches Epstein files, court docs, news
3. Results appear on crime board
4. Sources are cited

## Updating Your Site

After deployment, any push to GitHub automatically updates:

```bash
# Make changes to index.html
# Then:
git add .
git commit -m "Updated database"
git push

# Vercel automatically deploys the update!
```

## Adding More People to Database

Edit `index.html` and find the `initialDatabase` object (around line 450):

```javascript
const initialDatabase = {
    // Add your entries here:
    "New Person Name": {
        degree: 1,  // 1 = direct connection
        photo: "https://commons.wikimedia.org/photo.jpg"
    },
    // Existing entries...
};
```

## Troubleshooting

### Site not loading?
- Check browser console (F12)
- Make sure `index.html` is in the root folder
- Try a hard refresh (Ctrl+Shift+R)

### AI search not working?
- The AI search uses Anthropic's API
- It has built-in fallback to the database
- Check browser console for errors

### Vercel deployment failed?
- Make sure `vercel.json` is present
- Check that `index.html` exists
- Try deleting `.vercel` folder and redeploy

## Need Help?

- Check the full README.md for detailed docs
- Open an issue on GitHub
- Check Vercel documentation

## What's Next?

- Customize the colors (see README.md)
- Add more people to the database
- Share with others for research
- Contribute improvements back

---

**You're done! Your AI-powered investigation board is live! 🎉**
