# Netlify Deployment Guide

## Quick Deployment Steps

### Method 1: Drag & Drop (Easiest - Recommended)

1. **Go to Netlify**
   - Visit: https://app.netlify.com/drop
   - You don't even need to sign up first!

2. **Prepare Your Files**
   - Open Finder and navigate to: `/Users/mac/Downloads/portfolio`
   - Select ALL files in the portfolio folder:
     - index.html
     - styles.css
     - script.js
     - profile.jpg
     - README.md

3. **Drag & Drop**
   - Drag all the selected files into the Netlify drop zone
   - Wait for upload to complete (usually takes 10-30 seconds)

4. **Get Your Live URL**
   - Netlify will give you a random URL like: `https://random-name-123456.netlify.app`
   - Your site is now LIVE! 🎉

5. **Optional: Customize Your URL**
   - Click "Site settings"
   - Click "Change site name"
   - Enter something like: `mireille-ishimwe-portfolio`
   - Your new URL: `https://mireille-ishimwe-portfolio.netlify.app`

### Method 2: Netlify CLI (For Advanced Users)

If you prefer using the command line:

```bash
# Install Netlify CLI
npm install -g netlify-cli

# Navigate to your portfolio
cd "/Users/mac/Downloads/portfolio"

# Deploy
netlify deploy

# Follow the prompts:
# - Create & configure a new site
# - Choose your team
# - Site name: mireille-ishimwe-portfolio
# - Deploy path: . (current directory)

# When ready for production:
netlify deploy --prod
```

### Method 3: Connect to GitHub (Best for Updates)

1. **Create a GitHub Repository**
   ```bash
   cd "/Users/mac/Downloads/portfolio"
   git init
   git add .
   git commit -m "Initial portfolio commit"
   ```

2. **Push to GitHub**
   - Create a new repository on GitHub.com
   - Follow GitHub's instructions to push your code

3. **Connect to Netlify**
   - Go to https://app.netlify.com
   - Click "New site from Git"
   - Choose GitHub
   - Select your repository
   - Click "Deploy site"

4. **Automatic Deployments**
   - Every time you push to GitHub, Netlify auto-deploys!

## What Happens After Deployment?

✅ Your portfolio will be live at a public URL
✅ Free SSL certificate (HTTPS)
✅ Free hosting forever
✅ Automatic CDN for fast loading worldwide
✅ Can update anytime by re-deploying

## Custom Domain (Optional)

If you have your own domain:
1. Go to Site settings > Domain management
2. Click "Add custom domain"
3. Follow the DNS configuration steps

## Troubleshooting

**Issue**: Files not showing correctly
- **Solution**: Make sure all files are in the root folder (not in subfolders)

**Issue**: Images not loading
- **Solution**: Check that profile.jpg is uploaded and the path in index.html is correct

**Issue**: Dark mode not working
- **Solution**: Make sure script.js is uploaded

## Your Portfolio Files Checklist

Before deploying, make sure you have:
- ✅ index.html
- ✅ styles.css
- ✅ script.js
- ✅ profile.jpg
- ✅ README.md (optional)

## Next Steps After Deployment

1. Test your live site on different devices
2. Share the URL on LinkedIn
3. Add it to your resume/CV
4. Share with potential employers

---

**Need Help?**
- Netlify Docs: https://docs.netlify.com
- Netlify Support: https://www.netlify.com/support

Good luck with your deployment! 🚀
