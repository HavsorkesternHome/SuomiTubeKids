# GitHub Pages Deployment Guide

Follow these steps to get your Finnish Kids YouTube app online:

## Step 1: Create a New Repository on GitHub

1. Go to https://github.com
2. Click the **"+"** button in top right corner
3. Select **"New repository"**
4. Name it: `finnish-kids-youtube` (or any name you like)
5. Make it **Public** (required for free GitHub Pages)
6. **DO NOT** check "Initialize with README" (we already have one)
7. Click **"Create repository"**

## Step 2: Upload Files

After creating the repository, you'll see a page with instructions. Choose **"uploading an existing file"**:

1. Click **"uploading an existing file"** link
2. Drag and drop these files:
   - `index.html`
   - `README.md`
3. Scroll down and click **"Commit changes"**

## Step 3: Enable GitHub Pages

1. In your repository, click **"Settings"** (top menu)
2. Click **"Pages"** in the left sidebar
3. Under "Source", select **"Deploy from a branch"**
4. Under "Branch", select **"main"** (or "master")
5. Keep the folder as **"/ (root)"**
6. Click **"Save"**

## Step 4: Wait and Access

1. Wait 1-2 minutes for GitHub to build your site
2. Refresh the Settings → Pages page
3. You'll see: **"Your site is live at https://[your-username].github.io/finnish-kids-youtube/"**
4. Click that link to test it!

## Step 5: Share with Friends

Just send them the URL: `https://[your-username].github.io/finnish-kids-youtube/`

## Troubleshooting

**If videos still don't play:**
- Make sure you're accessing via https:// (not file://)
- Try different browsers (Chrome usually works best)
- Check browser console (F12) for errors

**If the page doesn't appear:**
- Wait a few more minutes
- Make sure the repository is Public
- Check that you selected the correct branch in Pages settings

## Updating the Site

To make changes:
1. Edit files in your repository
2. Commit the changes
3. Wait 1-2 minutes for GitHub to rebuild
4. Your changes will be live!
