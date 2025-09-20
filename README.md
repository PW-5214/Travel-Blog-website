# Travel Blog Website 🌍

A modern, responsive travel blog website built with HTML, CSS, and JavaScript. Features a clean design, photo gallery, blog posts, and contact functionality.

## 🚀 Features

- **Responsive Design** - Works perfectly on desktop, tablet, and mobile
- **Dark/Light Mode** - Toggle between themes with smooth transitions
- **Photo Gallery** - Filterable gallery with lightbox functionality
- **Blog Section** - Multiple blog posts with categories and tags
- **Contact Form** - Interactive contact form with validation
- **SEO Optimized** - Meta tags and semantic HTML structure
- **Fast Loading** - Optimized images and efficient CSS/JS
- **Modern UI/UX** - Clean design with smooth animations

## 📁 Project Structure

```
travel-blog-website/
├── index.html          # Homepage
├── about.html          # About page
├── blog.html           # Blog listings
├── post.html           # Individual blog post
├── gallery.html        # Photo gallery
├── contact.html        # Contact page
├── styles.css          # Main stylesheet
├── script.js           # JavaScript functionality
├── package.json        # Project configuration
├── vercel.json         # Vercel deployment config
└── README.md           # This file
```

## 🛠️ Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with CSS Grid and Flexbox
- **JavaScript** - Interactive functionality
- **Font Awesome** - Icons
- **Google Fonts** - Typography
- **Unsplash** - High-quality images

## 🚀 Deployment to Vercel

### Prerequisites
- Git installed on your system
- GitHub account
- Vercel account (free)

### Step 1: Create GitHub Repository

1. Go to [GitHub](https://github.com) and create a new repository
2. Name it `travel-blog-website` (or your preferred name)
3. Don't initialize with README (we already have one)
4. Copy the repository URL

### Step 2: Push to GitHub

```bash
# Add your GitHub repository as origin
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git

# Push to GitHub
git push -u origin master
```

### Step 3: Deploy to Vercel

1. Go to [Vercel](https://vercel.com) and sign in
2. Click "New Project"
3. Import your GitHub repository
4. Vercel will automatically detect it's a static site
5. Click "Deploy" - that's it!

### Alternative: Deploy via Vercel CLI

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy from project directory
vercel

# Follow the prompts to deploy
```

## 🎨 Customization

### Content
- Replace sample content in HTML files
- Update images in gallery and posts
- Modify contact information
- Change social media links

### Styling
- Edit `styles.css` for design changes
- Update color variables in CSS
- Modify fonts in HTML head sections

### Images
- Replace Unsplash URLs with your own images
- Optimize images for web performance
- Update alt text for accessibility

## 📱 Responsive Breakpoints

- Mobile: 320px - 768px
- Tablet: 769px - 1024px
- Desktop: 1025px and above

## 🌟 Features Overview

### Homepage
- Hero banner with call-to-action
- Featured blog posts section
- Newsletter signup form
- Social media links

### Blog Section
- Blog post listings with categories
- Individual post pages with images
- Related posts section
- Category filtering

### Gallery
- Filterable photo grid
- Lightbox functionality
- Category filters (Landscapes, Cities, Beaches, etc.)
- Hover effects

### About Page
- Personal story section
- Travel statistics
- Journey timeline
- Core values

### Contact Page
- Contact form with validation
- Contact information
- Embedded map
- FAQ section

## 🔧 Development

### Local Development
```bash
# Start local server
python -m http.server 8000

# Or use Node.js
npx serve .
```

### File Structure
- All HTML files are in the root directory
- CSS and JavaScript are separate files
- Images are linked from external sources (Unsplash)
- No build process required - it's a static site

## 📄 License

MIT License - feel free to use this project for personal or commercial purposes.

## 🤝 Contributing

Feel free to fork this project and submit pull requests for improvements.

## 📞 Support

If you encounter any issues during deployment or customization, feel free to reach out or create an issue in the repository.

---

**Live Demo**: [Your Vercel URL will be here after deployment]

**Happy traveling and blogging!** ✈️🌍