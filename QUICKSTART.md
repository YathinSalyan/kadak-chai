# 🚀 QUICK START - 3 Steps to Deploy

## Step 1: Create GitHub Repository
1. Go to https://github.com/new
2. Repository name: `kadak-chai-pos`
3. Set to Public
4. Click "Create repository"

## Step 2: Upload Files
1. Click "uploading an existing file"
2. Drag and drop ALL files from this folder:
   - index.html
   - package.json
   - README.md
   - .gitignore
3. Click "Commit changes"

## Step 3: Deploy to Render
1. Go to https://dashboard.render.com
2. Click "New +" → "Web Service"
3. Click "Connect GitHub" and authorize
4. Select your `kadak-chai-pos` repository
5. Fill in:
   - Name: `kadak-chai-pos`
   - Environment: `Node`
   - Build Command: `npm install`
   - Start Command: `npm start`
   - Instance Type: `Free`
6. Click "Create Web Service"

## Done! 🎉
Wait 2-3 minutes for deployment.
Your app will be live at: `https://kadak-chai-pos.onrender.com`

## Default Login
- Username: Admin
- Password: admin123

---

## Alternative: Static Site (Simpler)
If the above doesn't work, try:
1. Same Steps 1-2 above
2. In Render, choose "Static Site" instead
3. Build Command: (leave empty)
4. Publish Directory: `.`
5. Deploy!

---

Need help? Read the full README.md
