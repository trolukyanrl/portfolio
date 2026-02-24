# Trolukya Sonowal - Portfolio Website

A modern, responsive portfolio website showcasing cross-platform mobile and web development skills.

## 🚀 Features

- **Modern Design**: Clean, professional design with smooth animations
- **Responsive**: Works perfectly on all devices (mobile, tablet, desktop)
- **Cross-Platform Focus**: Highlights React Native, Flutter, Xamarin, and web development skills
- **Interactive Portfolio**: Filter projects by category (Mobile, Web, Cross-Platform)
- **Dark/Light Theme**: Toggle between themes with persistent preferences
- **Contact Form**: Functional contact form with validation
- **Performance Optimized**: Fast loading with lazy loading and optimized assets
- **SEO Friendly**: Proper meta tags and structured data

## 🛠️ Technologies Used

- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Styling**: CSS Grid, Flexbox, CSS Variables
- **Animations**: CSS Keyframes, Intersection Observer API
- **Responsive Design**: Mobile-first approach with media queries
- **Performance**: Lazy loading, optimized assets

## 📁 Project Structure

```
portfolio-website/
├── index.html          # Main HTML file
├── styles.css          # CSS styles and animations
├── script.js           # JavaScript functionality
├── assets/             # Images and media files
│   ├── project1.jpg    # E-commerce app screenshot
│   ├── project2.jpg    # Task management app screenshot
│   ├── project3.jpg    # Fitness tracker app screenshot
│   ├── project4.jpg    # Social media app screenshot
│   ├── project5.jpg    # Analytics dashboard screenshot
│   ├── project6.jpg    # Travel guide app screenshot
│   └── favicon.ico     # Website favicon
└── README.md           # This file
```

## 🚀 Deployment Options

### Option 1: GitHub Pages (Recommended - Free)

1. **Create a GitHub Repository**
   ```bash
   # Create new repository on GitHub
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/yourusername/your-repo-name.git
   git push -u origin main
   ```

2. **Enable GitHub Pages**
   - Go to your repository on GitHub
   - Click on "Settings" tab
   - Scroll down to "Pages" section
   - Under "Source", select "Deploy from a branch"
   - Choose "main" branch and "/ (root)" folder
   - Click "Save"

3. **Your site will be live at:**
   ```
   https://yourusername.github.io/your-repo-name
   ```

### Option 2: Netlify (Alternative - Free)

1. **Upload to Netlify**
   - Go to [netlify.com](https://netlify.com)
   - Sign up for free account
   - Drag and drop the `portfolio-website` folder to Netlify's deploy area
   - Or connect your GitHub repository

2. **Your site will be live at:**
   ```
   https://your-random-name.netlify.app
   ```

### Option 3: Vercel (Alternative - Free)

1. **Deploy to Vercel**
   - Go to [vercel.com](https://vercel.com)
   - Sign up for free account
   - Connect your GitHub repository
   - Vercel will automatically deploy your site

2. **Your site will be live at:**
   ```
   https://your-project-name.vercel.app
   ```

## 🌐 Custom Domain Setup

### For GitHub Pages:

1. **Purchase a Domain**
   - Buy `trolukyasonowal.com` from registrars like:
     - Namecheap
     - GoDaddy
     - Google Domains
     - Cloudflare

2. **Configure DNS Settings**
   - In your domain registrar's DNS settings, add these records:
     ```
     Type: A
     Name: @
     Value: 185.199.108.153
     TTL: 1 hour
     
     Type: A
     Name: @
     Value: 185.199.109.153
     TTL: 1 hour
     
     Type: A
     Name: @
     Value: 185.199.110.153
     TTL: 1 hour
     
     Type: A
     Name: @
     Value: 185.199.111.153
     TTL: 1 hour
     
     Type: CNAME
     Name: www
     Value: yourusername.github.io
     TTL: 1 hour
     ```

3. **Configure GitHub Pages**
   - In your repository settings, under "Pages" section
   - Custom domain: `trolukyasonowal.com`
   - Check "Enforce HTTPS" (will be available after DNS propagates)

### For Netlify:

1. **Add Domain in Netlify**
   - In your Netlify dashboard
   - Go to Site settings > Domain management
   - Add custom domain: `trolukyasonowal.com`

2. **Configure DNS**
   - Netlify provides DNS records to add to your domain registrar
   - Usually involves adding A records or CNAME records

### For Vercel:

1. **Add Domain in Vercel**
   - In your Vercel dashboard
   - Go to Settings > Domains
   - Add your domain: `trolukyasonowal.com`

2. **Configure DNS**
   - Vercel provides DNS configuration instructions
   - Add the provided records to your domain registrar

## 🎨 Customization

### Update Personal Information

1. **Basic Info** (in `index.html`):
   ```html
   <title>Trolukya Sonowal | Mobile & Web Developer</title>
   <meta name="description" content="Your updated description">
   ```

2. **Contact Information** (in `index.html`):
   ```html
   <p>trolukya@example.com</p>
   <p>+91 XXXXX XXXXX</p>
   <p>Assam, India</p>
   ```

3. **Social Links** (in `index.html`):
   ```html
   <a href="https://linkedin.com/in/yourprofile"><i class="fab fa-linkedin"></i></a>
   <a href="https://github.com/yourusername"><i class="fab fa-github"></i></a>
   ```

### Update Portfolio Projects

1. **Replace Images**: Replace the placeholder images in the `assets/` folder
2. **Update Project Details**: Modify project names, descriptions, and technologies in `index.html`
3. **Add New Projects**: Copy the portfolio item structure and add your own projects

### Update Skills

Modify the skill levels and names in `index.html`:
```html
<div class="skill-level" style="width: 90%"></div>
```

## 🔧 Development

### Local Development

1. **Open in Browser**
   ```bash
   # Simply open index.html in your browser
   # No build tools required!
   ```

2. **Live Server** (Optional)
   - Install "Live Server" extension in VS Code
   - Right-click on `index.html` and select "Open with Live Server"

### Browser Support

- Chrome (Latest)
- Firefox (Latest)
- Safari (Latest)
- Edge (Latest)

## 📱 Mobile Optimization

The website is optimized for mobile devices with:
- Touch-friendly navigation
- Optimized touch targets
- Mobile-specific animations
- Fast loading times

## 🌙 Theme System

The website includes a dark/light theme toggle that:
- Persists user preference using localStorage
- Smoothly transitions between themes
- Maintains accessibility standards

## 📊 Performance

The website is optimized for performance with:
- Minimal JavaScript
- Optimized CSS
- Lazy loading for images
- Efficient animations
- Fast loading times

## 🤝 Contributing

Feel free to fork this repository and make improvements!

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Support

If you find this project helpful, consider giving it a ⭐ on GitHub!

---

**Built with ❤️ for aspiring developers**