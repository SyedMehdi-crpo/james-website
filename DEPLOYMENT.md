# Vercel Deployment Guide

## ✅ Pre-Deployment Checklist

- [ ] All HTML files at root level (index.html, birthday-surprise.html, birthday-gift.html)
- [ ] CSS files properly named (birthday-gift-style.css)
- [ ] JS files in place (birthday-gift-script.js)
- [ ] Images folder created with required images
- [ ] vercel.json configuration file present
- [ ] .gitignore file in place
- [ ] All links tested locally

## 🚀 Deployment Steps

### Method 1: Using Vercel CLI (Recommended)

```bash
# 1. Install Vercel CLI
npm install -g vercel

# 2. Navigate to your project folder
cd my-website

# 3. Deploy
vercel

# Follow the prompts and your site will be live!
```

### Method 2: GitHub + Vercel Integration

```bash
# 1. Initialize Git
git init
git add .
git commit -m "Initial commit: Birthday website"

# 2. Push to GitHub
git remote add origin https://github.com/yourusername/my-website.git
git push -u origin main

# 3. Go to vercel.com
# - Click "Import Project"
# - Select your GitHub repository
# - Click Deploy
# Done! ✨
```

### Method 3: Direct Upload

1. Go to [vercel.com](https://vercel.com)
2. Log in or sign up (free account)
3. Click "Add New" → "Project"
4. Drag and drop your `my-website` folder
5. Click Deploy
6. Your site goes live in seconds!

## 📋 File Structure for Deployment

Your deployed site should have this structure:

```
/
├── index.html
├── birthday-surprise.html
├── birthday-gift.html
├── birthday-gift-style.css
├── birthday-gift-script.js
├── vercel.json
├── images/
│   ├── photo1.jpeg
│   ├── photo2.jpeg
│   ├── flag1.png
│   ├── hat.png
│   └── gift-pic.png
└── README.md
```

## 🔗 After Deployment

Once deployed, you'll get a URL like:
```
https://your-project-name.vercel.app
```

### Share it with your special person! 🎉

You can also:
- Add a custom domain
- Set up automatic deployments from GitHub
- Configure environment variables (if needed)
- View analytics and logs

## 🐛 Troubleshooting

### "Images not found"
- Verify the images folder is at root level
- Check image filenames exactly match: photo1.jpeg, photo2.jpeg, etc.
- Ensure image files are actually in the images folder

### "CSS/JS not loading"
- Check file names: `birthday-gift-style.css`, `birthday-gift-script.js`
- Verify they're at root level (not in subfolders)
- Clear browser cache (Ctrl+Shift+Delete)

### "Links not working"
- Verify all HTML files are at root level
- Check relative paths are correct
- Test locally first with a simple HTTP server

### "Passcode page doesn't work"
- Open index.html in your browser
- Open DevTools (F12) → Console
- Check for any JavaScript errors

## 🌍 Custom Domain

Want to use your own domain? Follow this after deployment:

1. In Vercel Dashboard, go to your project
2. Settings → Domains
3. Add your custom domain
4. Follow the DNS setup instructions
5. Wait 24-48 hours for DNS propagation

## 🔄 Updates & Redeploy

After making changes:

```bash
# If using CLI
vercel --prod

# If using GitHub
git add .
git commit -m "Update: [description]"
git push
# (Auto-deploys if connected to Vercel)

# If using direct upload
# Just drag and drop the folder again in Vercel
```

## 💡 Pro Tips

1. **Test locally first**: Open index.html in your browser to test before deploying
2. **Optimize images**: Compress images to reduce load time
3. **Monitor performance**: Use Vercel's Analytics to track usage
4. **Version control**: Always commit changes before deploying
5. **Backup**: Keep a copy of your original files

## 📞 Support

- **Vercel Docs**: https://vercel.com/docs
- **GitHub Pages Alternative**: Push to GitHub Pages for free hosting
- **Netlify Alternative**: Similar to Vercel, also free with custom domains

---

**Your website is ready to go live!** 🚀✨
