# 🚀 Frontend (Vercel) + Backend (Railway) Deployment Guide

## 📋 Overview
- **Frontend**: Static HTML/CSS/JS → Deploy to Vercel
- **Backend**: Node.js + SQLite → Deploy to Railway

---

## 🎯 STEP 1: Deploy Backend to Railway

### 1. Create Railway Account
1. Go to https://railway.app
2. Sign up with GitHub
3. Click "New Project"

### 2. Import Your Repository
1. Click "Deploy from GitHub repo"
2. Select your `rvrjc-library-system` repository
3. Railway will detect Node.js

### 3. Configure Environment Variables
Add these in Railway Settings:
```
NODE_ENV=production
SESSION_SECRET=your-secret-key-change-this-in-production
ADMIN_REGISTRATION_CODE=ADMIN2024
```

### 4. Deploy
- Click "Deploy"
- Wait for deployment to complete
- Copy your Railway URL (e.g., `https://your-app.railway.app`)

---

## 🎯 STEP 2: Configure Frontend

### 1. Update API URL
Edit `frontend/js/config.js`:
```javascript
const API_BASE_URL = 'https://your-railway-app-url.railway.app';
```

### 2. Add config.js to all HTML files
Add this line to every HTML file in `<head>`:
```html
<script src="/js/config.js"></script>
```

### 3. Update all API calls
Replace all `/api/` calls with:
```javascript
`${window.API_BASE_URL}/api/`
```

---

## 🎯 STEP 3: Deploy Frontend to Vercel

### 1. Create New Vercel Project
1. Go to https://vercel.com
2. Click "New Project"
3. Import your repository
4. **Root Directory**: `frontend`
5. **Framework Preset**: Other
6. Click "Deploy"

### 4. Configure Domain (Optional)
- Your app will be live at: `https://your-project.vercel.app`
- You can add a custom domain in Vercel settings

---

## 🔥 QUICK DEPLOY COMMANDS

### Backend (Railway):
```bash
# Push backend changes
git add .
git commit -m "Backend ready for Railway deployment"
git push origin main
```

### Frontend (Vercel):
```bash
# Push frontend changes
git add frontend/
git commit -m "Frontend ready for Vercel deployment"
git push origin main
```

---

## ✅ TESTING

1. **Backend Test**: Visit `https://your-railway-app.railway.app/api/me`
2. **Frontend Test**: Visit `https://your-project.vercel.app`
3. **Integration**: Try logging in through the frontend

---

## 🚨 TROUBLESHOOTING

### CORS Issues:
- Ensure CORS middleware is in server.js
- Check that API_BASE_URL is correct

### Session Issues:
- Ensure both frontend and backend use HTTPS
- Check cookie settings in Railway environment

### Database Issues:
- Railway uses `/tmp/library.db` for SQLite
- Database persists between deployments

---

## 🎉 DEPLOYMENT COMPLETE!

Your library system is now live with:
- **Frontend**: `https://your-project.vercel.app`
- **Backend**: `https://your-railway-app-url.railway.app`

Users will interact with the Vercel frontend, which communicates with the Railway backend API.
