# Suvarna Shimbre - Professional Portfolio

A modern, responsive portfolio website showcasing skills, projects, and experience as an MCA student and aspiring software developer.

## 🚀 Features

- **Fully Responsive Design** - Works seamlessly on desktop, tablet, and mobile devices
- **Modern Dark Theme** - Professional and eye-catching design
- **Project Showcase** - Detailed project cards with technologies and features
- **Skills Section** - Organized by categories (Languages, Frontend, Backend, etc.)
- **Timeline Experience** - Professional experience visualization
- **Contact Form** - Easy way for recruiters to get in touch
- **Smooth Animations** - Engaging fade-in and scroll effects
- **Mobile Menu** - Hamburger navigation for small screens

## 📁 Project Structure

```
Portfolio/
├── index.html          # Main HTML file
├── styles.css          # All styling and responsive design
├── script.js           # JavaScript for interactivity
├── profile.jpg         # Your passport photo (add this)
├── resume.pdf          # Your resume PDF (add this)
└── README.md          # This file
```

## ⚙️ Setup Instructions

### Step 1: Add Your Photo
1. Get your passport photo (JPG or PNG format)
2. Rename it to `profile.jpg`
3. Place it in the Portfolio folder (same directory as index.html)

### Step 2: Add Your Resume
1. Export your resume as PDF
2. Rename it to `resume.pdf`
3. Place it in the Portfolio folder

### Step 3: Update Your Information (if needed)
Edit the HTML file and update:
- Email address: `suvarnashimbre@gmail.com`
- Phone: `+91 7821093553`
- GitHub: `https://github.com/suvarnashimbre`
- LinkedIn: `https://www.linkedin.com/in/suvarna-shimbre`

### Step 4: View the Portfolio
1. Open `index.html` in your browser
2. Or use a local server:
   ```bash
   python -m http.server 8000
   # or
   python -m SimpleHTTPServer 8000
   ```
3. Visit `http://localhost:8000`

## 🎨 Color Scheme

- **Primary Color**: `#FF6B35` (Orange)
- **Secondary Color**: `#004E89` (Dark Blue)
- **Accent Color**: `#1F77F3` (Blue)
- **Background**: `#0D1B2A` (Very Dark Blue)

## 📱 Responsive Breakpoints

- **Desktop**: Full layout with all features
- **Tablet** (≤ 768px): Adjusted grid layouts
- **Mobile** (≤ 480px): Single column layouts, mobile menu

## 🔧 Customization Guide

### Change Colors
Edit the CSS variables at the top of `styles.css`:
```css
:root {
    --primary-color: #FF6B35;
    --secondary-color: #004E89;
    /* ... more variables ... */
}
```

### Add More Projects
1. Open `index.html`
2. Find the `<!-- Projects Section -->`
3. Duplicate a project card and update the information
4. Save and refresh

### Update Skills
1. Open `index.html`
2. Find the `<!-- Skills Section -->`
3. Add or remove skill tags as needed

### Modify Content
All text content is in `index.html`. Simply edit the text between HTML tags.

## 📧 Contact Form

The contact form uses `mailto:` functionality. When someone fills out the form, it will:
1. Open their default email client
2. Pre-fill your email address
3. Include the sender's name and message

## 🌐 Deployment Options

### Option 1: GitHub Pages
1. Create a GitHub repository: `suvarna-portfolio`
2. Push all files to the repository
3. Go to Settings → Pages
4. Select main branch as source
5. Your portfolio will be live at: `https://suvarnashimbre.github.io/suvarna-portfolio/`

### Option 2: Netlify
1. Drag and drop the Portfolio folder to Netlify
2. Get instant deployment with custom domain support

### Option 3: Vercel
1. Import your GitHub repository
2. Deploy automatically with each push

## ✨ Features Breakdown

### Hero Section
- Welcoming introduction
- Call-to-action buttons
- Animated profile picture

### About Me
- Personal introduction
- Statistics (Hours Learning, Projects, Internships)
- Education details with CGPA

### Skills
- 6 skill categories
- Visual tags with hover effects
- "Currently Learning" section highlighted

### Projects
- 2 featured projects
- Technology stack display
- Detailed feature list
- GitHub links

### Experience
- Timeline visualization
- Professional experience details
- Key responsibilities and learnings

### Contact
- Multiple contact methods
- Social media links
- Contact form
- Email and phone information

## 🚀 Performance Tips

1. **Optimize Images**: Keep profile.jpg under 500KB
2. **Use Compression**: Compress resume.pdf using online tools
3. **Browser Caching**: Deploy to a CDN for faster loading
4. **Lazy Loading**: Consider for images if adding more

## 🔒 Best Practices

✅ Do:
- Keep content up-to-date
- Use professional language
- Include real projects you've built
- Keep design clean and minimal
- Test on mobile devices
- Use high-quality photo

❌ Don't:
- Use overly complex animations
- Include personal opinions on controversial topics
- Leave empty sections
- Use low-resolution images
- Forget to update projects section

## 📞 Support & Updates

For updates or modifications:
1. Backup your current portfolio
2. Make one change at a time
3. Test changes in browser
4. Deploy when satisfied

## 📄 License

This portfolio template is free to use and modify.

## 🎯 Next Steps

1. ✅ Add profile.jpg and resume.pdf
2. ✅ Test all links and forms
3. ✅ Check on mobile devices
4. ✅ Deploy to GitHub Pages or similar
5. ✅ Share with recruiters!

---

**Created for**: Suvarna Shimbre  
**Portfolio Version**: 1.0  
**Last Updated**: 2024

Good luck with your career! 🚀
