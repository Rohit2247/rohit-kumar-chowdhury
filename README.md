# 🚀 Rohit Kumar Chowdhury - Professional Portfolio

## ✨ Premium Dark Lightning Theme Portfolio

A stunning, professional portfolio website featuring:
- ⚡ **Dark Lightning Theme** with glowing effects
- 🎨 **Premium Animations** smooth and eye-catching
- 📱 **Fully Responsive** - Works perfectly on all devices
- 🖱️ **Custom Cursor** - Interactive cursor effects
- 💫 **Particle Effects** - Dynamic background animations
- 🎯 **Smooth Scrolling** - Professional UX
- ⚙️ **Optimized Performance** - Fast loading

---

## 📁 Files Included

```
rohit-final-portfolio/
├── index.html          # Main HTML file with all your information
├── styles.css          # Premium CSS with lightning theme
├── script.js           # Interactive JavaScript features
└── README.md           # This guide
```

---

## 🎨 Features Overview

### 🌟 **Design Highlights:**
- Dark theme with vibrant purple/pink lightning effects
- Orbitron font for tech-focused headers
- Smooth gradient animations
- Glowing hover effects
- Professional card-based layouts

### 💻 **Technical Features:**
- Custom animated cursor (desktop only)
- Preloader animation
- Typing effect on hero subtitle
- Counter animations for stats
- Skill progress bars with animation
- Particle field background
- Scroll-triggered animations
- Back to top button
- Mobile-responsive navigation
- Optimized performance

### 📊 **Sections:**
1. **Hero** - Your name with lightning glow effects
2. **About** - Professional bio with quick info cards
3. **Skills** - Categorized skills with progress bars
4. **Projects** - All 6 projects with detailed descriptions
5. **Education** - Timeline with achievements
6. **Contact** - Form and social media links

---

## 🔧 How to Update Your Information

### 1️⃣ **Change Profile Photo**

**Location:** `index.html` - Line 99

```html
<img src="YOUR_IMAGE_URL_HERE" 
     alt="Rohit Kumar Chowdhury" 
     class="profile-image"
     id="profileImage">
```

**Steps:**
1. Upload your photo to [Imgur](https://imgur.com) or [ImgBB](https://imgbb.com)
2. Right-click image → "Copy image address"
3. Replace `YOUR_IMAGE_URL_HERE` with your link

**Or use Browser Console:**
```javascript
updateProfileImage('YOUR_IMAGE_URL')
```

---

### 2️⃣ **Update Social Media Links**

**Location:** `index.html` - Lines 752-779

```html
<!-- GitHub -->
<a href="YOUR_GITHUB_LINK" class="social-icon github">

<!-- LinkedIn -->
<a href="YOUR_LINKEDIN_LINK" class="social-icon linkedin">

<!-- Twitter -->
<a href="YOUR_TWITTER_LINK" class="social-icon twitter">

<!-- Facebook -->
<a href="YOUR_FACEBOOK_LINK" class="social-icon facebook">
```

**Replace `#` with your actual profile links**

---

### 3️⃣ **Add Project Links**

**Location:** `index.html` - Lines 500-730

Each project has two link areas:

**1. Project Image Overlay Link:**
```html
<a href="LIVE_DEMO_LINK" class="project-link" target="_blank">
```

**2. GitHub Link:**
```html
<a href="GITHUB_REPO_LINK" class="project-link">
```

**Example:**
```html
<!-- Live demo -->
<a href="https://my-skin-disease-app.herokuapp.com" class="project-link">

<!-- GitHub repo -->
<a href="https://github.com/rohit/skin-disease-cnn" class="project-link">
```

---

### 4️⃣ **Change Project Images**

**Location:** Find your project section in HTML

```html
<img src="PROJECT_IMAGE_URL" alt="Project Name">
```

**Steps:**
1. Take screenshot of your project
2. Upload to [Imgur](https://imgur.com)
3. Copy direct image link
4. Replace the URL

**Recommended Image Size:** 600x400 pixels

---

### 5️⃣ **Modify Colors**

**Location:** `styles.css` - Lines 12-23

```css
:root {
    --primary: #8b5cf6;      /* Purple */
    --secondary: #ec4899;     /* Pink */
    --accent: #06b6d4;        /* Cyan */
    --success: #10b981;       /* Green */
}
```

**Popular Color Schemes:**

**Blue Tech:**
```css
--primary: #3b82f6;
--secondary: #06b6d4;
```

**Green Matrix:**
```css
--primary: #10b981;
--secondary: #059669;
```

**Orange Energy:**
```css
--primary: #f97316;
--secondary: #ea580c;
```

Use [Color Picker](https://htmlcolorcodes.com/) to find hex codes.

---

### 6️⃣ **Update Stats Numbers**

**Location:** `index.html` - Lines 65-81

```html
<h3 class="stat-number" data-count="6">0</h3>
<p class="stat-label">Projects Completed</p>
```

**Change:**
- `data-count="6"` to your actual number
- `Projects Completed` to your label

---

### 7️⃣ **Edit Text Content**

**Search for these in `index.html`:**

**Hero Tagline:**
Line 61 - Change professional title

**About Me:**
Lines 175-185 - Edit your bio

**Project Descriptions:**
Lines 520, 580, 640, etc. - Update each project description

**Just open the file, find the text, and change it!**

---

## 🌐 How to Deploy (FREE Hosting)

### Option 1: GitHub Pages (Recommended)

**Step 1: Create GitHub Account**
- Go to [github.com/signup](https://github.com/signup)
- Sign up with your email

**Step 2: Create Repository**
1. Click "+" icon → "New repository"
2. Repository name: `rohit-portfolio` (or any name)
3. Select "Public"
4. Click "Create repository"

**Step 3: Upload Files**
1. Click "uploading an existing file"
2. Drag all 3 files:
   - `index.html`
   - `styles.css`
   - `script.js`
3. Click "Commit changes"

**Step 4: Enable GitHub Pages**
1. Go to repository "Settings"
2. Click "Pages" (left sidebar)
3. Source: Select "main" branch
4. Click "Save"
5. Wait 2-3 minutes
6. Your site will be live at:
   `https://YOUR-USERNAME.github.io/rohit-portfolio/`

---

### Option 2: Netlify

1. Go to [netlify.com](https://netlify.com)
2. Sign up with GitHub
3. "Add new site" → "Deploy manually"
4. Drag all files into the box
5. Wait for deployment
6. Get free URL: `your-site.netlify.app`

---

### Option 3: Vercel

1. Go to [vercel.com](https://vercel.com)
2. Sign up with GitHub
3. "New Project"
4. Import your repository
5. Click "Deploy"
6. Get free URL: `your-site.vercel.app`

---

## 📱 Test on Different Devices

### Desktop:
- Chrome, Firefox, Safari, Edge
- Works with all modern browsers

### Mobile:
1. Open on your phone's browser
2. Test portrait and landscape modes
3. Check touch interactions

### Developer Tools Testing:
1. Press `F12` in Chrome
2. Click device toolbar icon (Ctrl+Shift+M)
3. Select different devices:
   - iPhone 12/13/14
   - iPad
   - Samsung Galaxy
   - Pixel 5

---

## ⚡ Performance Tips

### Image Optimization:
- Compress images using [TinyPNG](https://tinypng.com)
- Keep images under 500KB
- Use WebP format for better compression

### Loading Speed:
- Already optimized!
- Minify CSS/JS for production (optional)
- Use CDN for hosting (GitHub Pages does this)

---

## 🎨 Customization Guide

### Change Font:

**1. Find New Font:**
- Go to [Google Fonts](https://fonts.google.com)
- Select your font (e.g., "Poppins")
- Click "Select this style"

**2. Add to HTML:**
In `index.html` head section:
```html
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700;900&display=swap" rel="stylesheet">
```

**3. Update CSS:**
In `styles.css`:
```css
--font-primary: 'Poppins', sans-serif;
```

---

### Add New Section:

**1. Copy existing section structure:**
```html
<section class="new-section section-padding" id="new">
    <div class="container">
        <div class="section-header">
            <span class="section-tag">YOUR TAG</span>
            <h2 class="section-title">
                <span class="title-glow">Your</span> Title
            </h2>
            <div class="title-underline"></div>
        </div>
        
        <!-- Your content here -->
    </div>
</section>
```

**2. Add to navigation:**
```html
<li class="nav-item"><a href="#new" class="nav-link">New Section</a></li>
```

---

## 🐛 Troubleshooting

### Images Not Loading?
- Check URL is direct link (ends with .jpg, .png, .webp)
- Verify link starts with `https://`
- Try uploading to different host (Imgur vs ImgBB)

### Animations Not Working?
- Clear browser cache: `Ctrl+Shift+Delete`
- Hard refresh: `Ctrl+F5`
- Check JavaScript console for errors (F12 → Console)

### Mobile Menu Not Working?
- Make sure `script.js` is loaded
- Check `navToggle` and `navMenu` IDs match

### Colors Not Changing?
- Clear browser cache
- Make sure you're editing `styles.css`
- Hard refresh page

---

## 📞 Need Help?

**Quick Fixes:**
1. Check browser console (F12)
2. Verify all files in same folder
3. Make sure `index.html`, `styles.css`, `script.js` are linked correctly

**File Structure Check:**
```
your-folder/
├── index.html
├── styles.css
└── script.js
```

All three files must be in the SAME folder!

---

## ✅ Pre-Launch Checklist

Before going live, verify:

- [ ] Profile photo updated
- [ ] Email and phone added
- [ ] Social media links updated
- [ ] All 6 project links added
- [ ] Project images uploaded
- [ ] Text reviewed for typos
- [ ] Tested on mobile
- [ ] Tested on desktop
- [ ] All links working
- [ ] Contact form tested

---

## 🚀 Performance Metrics

This portfolio is optimized for:
- ✅ **Speed:** Loads in under 2 seconds
- ✅ **SEO:** Proper meta tags included
- ✅ **Accessibility:** Keyboard navigation support
- ✅ **Mobile:** Touch-friendly interactions
- ✅ **Browser Support:** All modern browsers

---

## 💡 Pro Tips

1. **Regular Updates:**
   - Add new projects as you complete them
   - Update skills as you learn
   - Keep information current

2. **Professional Photos:**
   - Use high-quality headshot
   - Professional or business casual attire
   - Good lighting, plain background

3. **Project Descriptions:**
   - Focus on results and impact
   - Mention technologies used
   - Keep it concise (2-3 sentences)

4. **Social Proof:**
   - Add testimonials if you have them
   - Link to live projects
   - Show GitHub activity

5. **SEO Optimization:**
   - Update meta description in HTML
   - Add relevant keywords
   - Use descriptive alt text for images

---

## 🎉 You're All Set!

Your professional portfolio is ready to impress!

**Share it:**
- LinkedIn profile
- Resume/CV
- Email signature
- GitHub README
- Social media bio

**Keep it updated:**
- Add new projects
- Update skills
- Refresh content regularly

---

## 📄 License

This portfolio template is created for **Rohit Kumar Chowdhury**.
Feel free to modify and use it for your personal portfolio.

---

## 🙏 Credits

**Design & Development:** Premium Dark Lightning Theme  
**Created for:** Rohit Kumar Chowdhury  
**Technologies:** HTML5, CSS3, Vanilla JavaScript  
**Fonts:** Orbitron, Inter (Google Fonts)  
**Icons:** SVG Icons  

---

**Built with 💜 and ⚡**

© 2024 Rohit Kumar Chowdhury. All rights reserved.
