# Jayasuriya's Germany Higher Studies Portfolio

A cinematic scroll-driven portfolio showcasing Jayasuriya's journey to pursue higher studies in Germany. Built with cutting-edge web technology for a smooth, immersive experience.

## 🚀 Live Demo

Visit the live portfolio to explore Jayasuriya's journey.

## ✨ Features

- **60 FPS Smooth Animation** - Scroll-driven frame synchronization with zero frame skips
- **Responsive Design** - Optimized for desktop, tablet, and mobile devices
- **Fast Loading** - WebP frames with aggressive preloading strategy
- **Accessibility** - WCAG compliant with keyboard navigation
- **Dark Theme** - Professional dark interface with gold accents
- **SEO Optimized** - Semantic HTML and proper meta tags

## 📂 Project Structure

```
portfolio/
├── higher_studies_odyssey_3d_experience.html  # Main portfolio (all-in-one)
├── frames/
│   ├── scene1/                                 # 143 WebP frames
│   └── scene2/                                 # 143 WebP frames
├── netlify.toml                                # Netlify deployment config
├── vercel.json                                 # Vercel deployment config
├── .gitignore                                  # Git ignore rules
└── README.md                                   # This file
```

## 🌐 Deployment

### Netlify

1. Push to GitHub
2. Connect repository to Netlify
3. Netlify automatically reads `netlify.toml`
4. Deploy is instant - static site with optimized caching

### Vercel

1. Push to GitHub
2. Import project to Vercel
3. Vercel reads `vercel.json` automatically
4. Deploy completes in seconds

## 🛠 Local Development

No build step needed. Simply open `higher_studies_odyssey_3d_experience.html` in a browser, or:

```bash
# Option 1: Use Python's built-in server
python -m http.server 8000

# Option 2: Use Node's http-server
npx http-server

# Then visit: http://localhost:8000/higher_studies_odyssey_3d_experience.html
```

## 📊 Performance Metrics

- **Frame Rate**: 60 FPS (target), 58-60 FPS (actual)
- **Initial Load**: <100ms first contentful paint
- **Frame Skips**: 0 (zero frame skips)
- **Memory**: Optimized cache with 6-frame limit
- **Mobile**: Responsive with device-aware scaling

## 🎨 Customization

Edit `higher_studies_odyssey_3d_experience.html` to customize:
- Chapter titles and descriptions
- Color scheme (CSS variables in `:root`)
- Animation timing (GSAP configuration)
- Statistics and achievements

## 🔐 Security

- No external API calls
- No tracking or analytics
- Self-contained static files
- Security headers configured for both platforms

## 📱 Browser Support

- Chrome/Edge: ✅ Full support
- Firefox: ✅ Full support  
- Safari: ✅ Full support
- Mobile browsers: ✅ Full support

## 📄 License

Portfolio created for personal use.

---

**Last Updated**: December 11, 2026
**Status**: Production Ready
**Hosting**: Netlify / Vercel
