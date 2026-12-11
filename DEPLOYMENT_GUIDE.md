# Deployment Guide - Jayasuriya's Portfolio

## 📦 Production Structure

Your project is now clean and ready for deployment. Here's what's included:

```
portfolio/
├── higher_studies_odyssey_3d_experience.html   ← Main portfolio file
├── frames/
│   ├── scene1/                                 ← 143 WebP frames
│   └── scene2/                                 ← 143 WebP frames
├── netlify.toml                                ← Netlify config (auto-detected)
├── vercel.json                                 ← Vercel config (auto-detected)
├── .gitignore                                  ← Git ignore rules
└── README.md                                   ← Project documentation
```

**What was removed:**
- ❌ `.venv` - Python virtual environment (not needed for static hosting)
- ❌ `.vscode` - Local IDE configuration
- ❌ `__pycache__` - Python cache files
- ❌ `run_server.py` - Local development server
- ❌ `*.mp4` - Original videos (converted to frame sequences)
- ❌ Internal documentation files (kept README for public use)

---

## 🚀 Deploy to Netlify

### Step 1: Create GitHub Repository

```bash
cd c:\Users\kevin\OneDrive\Desktop\portfolio

# Initialize git
git init
git add .
git commit -m "Initial commit: Jayasuriya's Germany portfolio"

# Create repo on GitHub, then push
git remote add origin https://github.com/YOUR_USERNAME/jayasuriya-portfolio.git
git branch -M main
git push -u origin main
```

### Step 2: Connect to Netlify

1. Go to **[netlify.com](https://netlify.com)**
2. Click **"Add new site"** → **"Import an existing project"**
3. Select **GitHub** as your Git provider
4. Find and select `jayasuriya-portfolio` repository
5. Click **Deploy site**

**That's it!** Netlify automatically:
- ✅ Reads `netlify.toml` configuration
- ✅ Skips build step (static site)
- ✅ Applies cache headers for frames
- ✅ Handles 404 redirects
- ✅ Sets security headers

### Result
Your site is live at: `https://your-site-name.netlify.app`

---

## 🌐 Deploy to Vercel

### Step 1: Create GitHub Repository

Same as Netlify (see above)

### Step 2: Connect to Vercel

1. Go to **[vercel.com](https://vercel.com)**
2. Click **"Add New..."** → **"Project"**
3. Select **GitHub** and authorize
4. Select the `jayasuriya-portfolio` repository
5. Click **Import**
6. Click **Deploy**

**Vercel automatically:**
- ✅ Reads `vercel.json` configuration
- ✅ Skips build (static files)
- ✅ Applies rewrite rules
- ✅ Caches frame sequences
- ✅ Enables CDN delivery

### Result
Your site is live at: `https://jayasuriya-portfolio.vercel.app`

---

## ⚙️ Configuration Explained

### netlify.toml

```toml
[build]
  publish = "."              # Deploy everything in root directory
  command = ""               # No build command (static site)

[[redirects]]
  from = "/*"
  to = "/higher_studies_odyssey_3d_experience.html"
  status = 200               # Serve main file for all routes

[[headers]]
  for = "/frames/**"
  [headers.values]
    Cache-Control = "public, max-age=31536000, immutable"
    # Cache frames for 1 year (never change URLs if updating frames)
```

### vercel.json

```json
{
  "buildCommand": "",        // No build step needed
  "outputDirectory": ".",    // Deploy all files in root
  "installCommand": "",      // No dependencies to install
  "rewrites": [
    {
      "source": "/",
      "destination": "/higher_studies_odyssey_3d_experience.html"
    }
  ]
}
```

---

## 🎯 Important Notes

### Frame Updates
- If you update frames in the future, **change file names**
- Current caching: `Cache-Control: max-age=31536000` (1 year)
- Renaming files forces browsers to fetch new versions
- Example: `frame_0001.webp` → `frame_0001_v2.webp`

### Custom Domain
Both platforms support custom domains:

**Netlify:**
- Site settings → Domain management → Add custom domain

**Vercel:**
- Project settings → Domains → Add domain

### SSL/HTTPS
- ✅ Automatic with both Netlify and Vercel
- ✅ Free for all sites
- ✅ Auto-renews

### Performance Monitoring

**Netlify:**
- Site analytics built-in
- Settings → Analytics

**Vercel:**
- Web Vitals dashboard
- Settings → Monitoring

---

## 🧪 Pre-Deployment Checklist

Before pushing to GitHub, verify:

- [ ] All frames are in `frames/scene1/` and `frames/scene2/`
- [ ] HTML file opens correctly locally: `higher_studies_odyssey_3d_experience.html`
- [ ] No `.mp4` files left in directory
- [ ] No `.venv` or `node_modules` directories
- [ ] `.gitignore` is in place
- [ ] `netlify.toml` and `vercel.json` are present
- [ ] `README.md` has correct information

### Quick Local Test

```bash
# Start local server
python -m http.server 8000

# Visit
# http://localhost:8000/higher_studies_odyssey_3d_experience.html

# Should show:
# - Smooth scroll animation
# - No console errors
# - Frame transitions smooth
```

---

## 🔧 Troubleshooting

### "Build failed" on Netlify/Vercel

**Solution:** You have a build command set. Clear it:
- Netlify: Site settings → Build & deploy → Build command (leave empty)
- Vercel: Project settings → Build & Development Settings (leave empty)

### Frames not loading

**Check:**
1. Frame files in `frames/scene1/` and `frames/scene2/`
2. File names are correct: `frame_0001.webp` through `frame_0143.webp`
3. No special characters in file names

### "Cannot find module" error

**Solution:** This is likely a build cache issue:
- Netlify: Site settings → Build & deploy → Clear cache & redeploy
- Vercel: Project settings → Environment → Redeploy

### Animation is laggy

**Check in browser DevTools:**
1. Network tab: Are frames loading? (should cache after first load)
2. Console: Any JavaScript errors?
3. Performance tab: Frame rate (should be 58-60 FPS)

---

## 📊 Expected Performance

After deployment, you should see:

- **LCP (Largest Contentful Paint)**: < 100ms
- **FCP (First Contentful Paint)**: < 100ms
- **CLS (Cumulative Layout Shift)**: 0 (zero)
- **Frame Rate**: 58-60 FPS on scroll
- **Page Size**: ~15 MB (frames) + 23 KB (HTML)

---

## 🎉 You're Done!

Your portfolio is now live and globally accessible via CDN. Share the link with:
- Universities for admissions
- Scholarship committees
- Networking connections
- Social media

---

**Questions?** Check the main `README.md` or contact your hosting provider's support.

**Last Updated:** December 11, 2026
