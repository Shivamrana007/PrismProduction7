# 🔷 Prism Production - Official Website

**Seven Minds, Infinite Perspectives, One Masterpiece**

A fully responsive, zero-error website for Prism Production creative agency. Built with HTML5, CSS3 (advanced animations), JavaScript (ES6+), and Node.js backend for automated notifications.

## 🚀 Quick Start

### Frontend (GitHub Pages / Vercel / Netlify)

1. **Replace placeholder assets** (see [Asset Guide](#-asset-replacement-guide))
2. Deploy the root folder to:
   - **GitHub Pages**: Push to `main` branch, enable Pages from root
   - **Vercel**: Connect repo, framework preset: "Other"
   - **Netlify**: Drag-drop the folder

### Backend (Node.js Server)

```bash
cd backend
cp .env.example .env
# Edit .env with your credentials
npm install
npm start
```

## 📁 Project Structure

```
prism-production/
├── index.html                  # Main HTML file
├── assets/
│   ├── css/
│   │   └── style.css          # Complete stylesheet
│   ├── js/
│   │   └── main.js            # All frontend JavaScript
│   ├── images/
│   │   ├── team/              # Team member photos (7 files)
│   │   ├── portfolio_thumbnails/  # Portfolio & testimonial images
│   │   ├── slider/            # Process slider images (raw, edit, delivery)
│   │   └── qr-code.jpg        # UPI QR code for payments
│   └── videos/
│       └── hero-bg.mp4        # Hero background video
└── backend/
    ├── backend.js             # Express server + automation
    ├── package.json           # Backend dependencies
    └── .env.example           # Environment config template
```

## 🖼️ Asset Replacement Guide

### Team Photos (7 files)
Place in `assets/images/team/`:
| File | Person | Size |
|------|--------|------|
| `shivam.jpg` | Shivam Rana | 400x400px |
| `gaytri.jpg` | Gaytri Suthar | 400x400px |
| `reetika.jpg` | Reetika Ranjan | 400x400px |
| `vaishnavi.jpg` | Vaishnavi | 400x400px |
| `jesika.jpg` | Jesika | 400x400px |
| `aditi.jpg` | Aditi | 400x400px |
| `angel.jpg` | Angel | 400x400px |

### Portfolio Thumbnails
Place in `assets/images/portfolio_thumbnails/`:
- `video-editing-1.jpg` through `video-editing-4.jpg`
- `3d-modeling-1.jpg` through `3d-modeling-4.jpg`
- `motion-graphics-1.jpg` through `motion-graphics-4.jpg`
- `web-development-1.jpg` through `web-development-4.jpg`
- `app-development-1.jpg` through `app-development-4.jpg`
- `thumbnail-design-1.jpg` through `thumbnail-design-4.jpg`
- `poster-design-1.jpg` through `poster-design-4.jpg`
- `cinematography-1.jpg` through `cinematography-4.jpg`
- Client logos: `4square-logo.jpg`, `orants-logo.jpg`, `marketingpoet-logo.jpg`, `eventastik-logo.jpg`

### Process Slider (3 images)
Place in `assets/images/slider/`:
- `raw.jpg` - Raw footage screen
- `edit.jpg` - Editing timeline
- `delivery.jpg` - Final delivery preview

### Other Assets
- `assets/videos/hero-bg.mp4` - Your showreel/hero video (MP4, H.264)
- `assets/images/qr-code.jpg` - UPI payment QR code (250x250px)
- `assets/images/favicon.ico` - Browser tab icon

## 🎨 Design System

| Token | Value | Usage |
|-------|-------|-------|
| Cyber Neon Mint | `#00FF66` | Primary accent, CTA, highlights |
| Emerald Mint Glow | `#00C853` | Gradient accents, hover states |
| Translucent Mint Aura | `rgba(0, 255, 102, 0.15)` | Subtle backgrounds, borders |
| Deep Charcoal | `#0B0E0C` | Main background |
| Dark Forest Graphite | `#141A17` | Cards, panels, modals |
| Text Primary | `#FFFFFF` | Headings, primary text |
| Text Secondary | `#A0AAB0` | Body text, descriptions |

## ⚡ Features

- ✅ **Zero-error**, production-ready code
- ✅ **Mobile responsive** - all breakpoints covered
- ✅ **Swipe-up fade animations** via Intersection Observer
- ✅ **Liquid filling progress bars** for tools proficiency
- ✅ **Image slider** with touch + auto-play
- ✅ **3-step order flow** with UPI payment UI
- ✅ **Service modals** with portfolio galleries
- ✅ **Social popup** (15s delay, non-intrusive)
- ✅ **Cookie consent banner** with localStorage
- ✅ **Careers "Coming Soon" modal**
- ✅ **SEO-optimized** meta tags
- ✅ **All hover/transition effects** (0.3s ease-in-out)

## 🔧 Backend Automation

### Order Flow
1. Client places order through frontend
2. `POST /api/order` triggers:
   - 📧 Auto-email to prismproduction7@gmail.com
   - 📱 WhatsApp message to +917858944993

### Payment Flow
1. Client confirms UPI payment
2. `POST /api/payment/success` triggers:
   - 📧 Receipt email to client
   - 📧 Notification to prismproduction7@gmail.com
   - 📱 WhatsApp alert to agency

## 🌐 Social Links

- **YouTube**: https://youtube.com/@PrismProduction7
- **Instagram**: https://www.instagram.com/prism_production7
- **LinkedIn**: https://www.linkedin.com/company/prism-production07/

## 📧 Contact

- **Email**: prismproduction7@gmail.com
- **Phone**: +91 78589 44993

---

© 2025 Prism Production. All rights reserved. Crafted with ❤️ by the 7 Friends.

