# Deployment Guide - Make Your Portfolio Live

This guide will help you deploy your portfolio website to a public URL that can be accessed from anywhere.

## Option 1: GitHub Pages (Recommended - Free & Easy)

### Step 1: Create a GitHub Account
If you don't have one, sign up at [github.com](https://github.com)

### Step 2: Create a New Repository
1. Go to GitHub and click "New repository"
2. Name it: `portfolio-website` (or any name you like)
3. Make it **Public** (required for free GitHub Pages)
4. **Don't** initialize with README (we already have files)
5. Click "Create repository"

### Step 3: Upload Your Files
Run these commands in your terminal:

```bash
cd /home/piruthika/portfolio-website

# Initialize git (if not already done)
git init

# Add all files
git add .

# Commit files
git commit -m "Initial commit - Portfolio website"

# Add your GitHub repository (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/portfolio-website.git

# Push to GitHub
git branch -M main
git push -u origin main
```

### Step 4: Enable GitHub Pages
1. Go to your repository on GitHub
2. Click **Settings** tab
3. Scroll down to **Pages** section (left sidebar)
4. Under "Source", select **main** branch
5. Click **Save**
6. Your site will be live at: `https://YOUR_USERNAME.github.io/portfolio-website`

**Note:** It may take a few minutes for the site to be available.

---

## Option 2: Netlify (Very Easy - Drag & Drop)

### Step 1: Create Netlify Account
Sign up at [netlify.com](https://www.netlify.com) (free)

### Step 2: Deploy
1. Go to [app.netlify.com](https://app.netlify.com)
2. Drag and drop your `/home/piruthika/portfolio-website` folder
3. Your site will be live instantly with a random URL like: `https://random-name-123.netlify.app`
4. You can customize the URL in site settings

---

## Option 3: Vercel (Free & Fast)

### Step 1: Install Vercel CLI
```bash
npm install -g vercel
```

### Step 2: Deploy
```bash
cd /home/piruthika/portfolio-website
vercel
```
Follow the prompts. Your site will be live at a `.vercel.app` URL.

---

## Option 4: Surge.sh (Simple Command Line)

### Step 1: Install Surge
```bash
npm install -g surge
```

### Step 2: Deploy
```bash
cd /home/piruthika/portfolio-website
surge
```
Follow the prompts. You'll get a URL like: `your-site-name.surge.sh`

---

## Custom Domain (Optional)

All these services allow you to add a custom domain:
- GitHub Pages: Settings → Pages → Custom domain
- Netlify: Site settings → Domain management
- Vercel: Project settings → Domains

---

## Quick Comparison

| Service | Ease | Free | Custom Domain | Best For |
|---------|------|------|---------------|----------|
| GitHub Pages | ⭐⭐⭐⭐ | ✅ | ✅ | Developers with GitHub |
| Netlify | ⭐⭐⭐⭐⭐ | ✅ | ✅ | Easiest deployment |
| Vercel | ⭐⭐⭐⭐ | ✅ | ✅ | Modern web apps |
| Surge.sh | ⭐⭐⭐ | ✅ | ❌ | Quick deployments |

---

## Recommended: GitHub Pages

I recommend GitHub Pages because:
- ✅ Completely free
- ✅ Easy to update (just push changes)
- ✅ Reliable and fast
- ✅ Supports custom domains
- ✅ Great for portfolios

Your site will be accessible at: `https://YOUR_USERNAME.github.io/portfolio-website`

