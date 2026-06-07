# Fernando Gnone de Oliveira - Data Scientist Portfolio

A modern, minimal portfolio website showcasing data science projects, skills, and expertise.

## 📋 Features

- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Modern UI**: Clean and professional design with smooth animations
- **Fast Loading**: Lightweight HTML, CSS, and JavaScript (no heavy frameworks)
- **SEO Friendly**: Proper semantic HTML and meta tags
- **Accessibility**: WCAG compliant structure
- **GitHub Pages Ready**: Easy deployment to GitHub Pages

## 📁 Project Structure

```
portfolio-website/
├── index.html              # Main portfolio page
├── assets/
│   ├── css/
│   │   └── style.css      # Main stylesheet
│   ├── js/
│   │   └── script.js      # Interactive features
│   ├── images/            # Project images and photos
│   └── resume.pdf         # Downloadable resume
├── README.md              # This file
└── .gitignore            # Git ignore file
```

## 🚀 Getting Started

### Local Development

1. Clone the repository:
```bash
git clone https://github.com/Fernando1981-fern/portfolio-website.git
cd portfolio-website
```

2. Open `index.html` in your browser or use a local server:
```bash
# Using Python 3
python -m http.server 8000

# Using Python 2
python -m SimpleHTTPServer 8000

# Using Node.js (with http-server)
npx http-server
```

3. Visit `http://localhost:8000` in your browser

## 📄 Customization

### Update Personal Information

Edit `index.html` to add your:
- Name and title
- Professional summary
- LinkedIn and GitHub URLs
- Contact information
- Project details

### Modify Styling

Edit `assets/css/style.css` to customize:
- Colors (update CSS variables at the top)
- Fonts
- Spacing
- Layout
- Animations

### Add Projects

Add new project cards in the Projects section:
```html
<div class="project-card">
    <h3>Project Title</h3>
    <p class="project-description">Project description...</p>
    <div class="project-tags">
        <span class="tag">Tag1</span>
        <span class="tag">Tag2</span>
    </div>
    <a href="https://github.com/..." class="project-link">View on GitHub →</a>
</div>
```

### Add Images

Place images in `assets/images/` folder. Update references in HTML:
```html
<img src="assets/images/your-image.jpg" alt="Description">
```

### Add Resume

1. Place your resume PDF in `assets/` folder as `resume.pdf`
2. Update the download link if filename differs

## 🌐 Deployment to GitHub Pages

### Method 1: Using GitHub Pages Settings

1. Push your code to GitHub:
```bash
git remote add origin https://github.com/Fernando1981-fern/portfolio-website.git
git branch -M main
git push -u origin main
```

2. Go to repository **Settings** → **Pages**
3. Select `main` branch as source
4. Your site will be available at `https://Fernando1981-fern.github.io/portfolio-website/`

### Method 2: Using a Custom Domain

1. Purchase a domain
2. In GitHub Pages settings, add your custom domain
3. Update DNS records at your domain provider
4. GitHub will provide specific instructions

## 📱 Responsive Breakpoints

- **Desktop**: 1200px and above
- **Tablet**: 768px - 1199px
- **Mobile**: Below 768px
- **Small Mobile**: Below 480px

## 🎨 Color Scheme

- **Primary**: #2c3e50 (Dark Blue-Gray)
- **Secondary**: #3498db (Light Blue)
- **Accent**: #e74c3c (Red)
- **Light**: #ecf0f1 (Off-White)
- **Dark**: #34495e (Darker Blue-Gray)

## 🔧 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## ✨ Features Included

- Smooth scrolling navigation
- Active link highlighting
- Fade-in animations on scroll
- Mobile-responsive design
- Fast loading (no external dependencies)
- Clean, semantic HTML
- Accessibility features

## 📞 Contact Information

- **Email**: fernandognone03@gmail.com
- **Phone**: (248) 729-3684
- **LinkedIn**: [Your LinkedIn Profile]
- **GitHub**: [Your GitHub Profile]
- **Location**: Farmington Hills, MI, USA

## 📝 License

This portfolio is open source and available under the MIT License.

## 🤝 Contributing

Feel free to fork this repository and customize it for your own portfolio!

---

**Ready to deploy?** Follow the [GitHub Pages deployment instructions](#-deployment-to-github-pages) above.
