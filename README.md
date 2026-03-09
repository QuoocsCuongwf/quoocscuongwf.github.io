# Personal Developer Portfolio

A clean, modern personal developer portfolio website built with pure HTML, CSS, and JavaScript. Designed for GitHub Pages deployment.

## 🌟 Features

- **Responsive Design** - Works seamlessly on desktop, tablet, and mobile devices
- **Dark Theme** - Modern tech aesthetic with neon blue/purple accents
- **Smooth Animations** - Subtle scroll animations and hover effects
- **Pure Vanilla Stack** - No frameworks, lightweight and fast
- **SEO Friendly** - Semantic HTML and proper meta tags
- **GitHub Pages Ready** - Static site, easy deployment

## 📁 Project Structure

```
portfolio/
├── index.html              # Main landing page
├── README.md              # This file
├── assets/
│   ├── css/
│   │   └── style.css      # All styling
│   ├── js/
│   │   └── script.js      # Interactive features
│   └── images/            # Place your images here
└── portfolio/             # Project detail pages
    ├── rag-system.html
    ├── face-recognition.html
    ├── bookstore-system.html
    ├── ewallet-system.html
    └── cinema-booking.html
```

## 🚀 Deployment to GitHub Pages

### Step 1: Create a GitHub Repository

1. Go to [GitHub](https://github.com) and log in
2. Click the **"+"** icon in the top right and select **"New repository"**
3. Name your repository: `<your-username>.github.io`
   - Example: If your username is `johndoe`, name it `johndoe.github.io`
4. Make sure it's set to **Public**
5. Click **"Create repository"**

### Step 2: Push Your Code

Open your terminal in the portfolio directory and run:

```bash
# Initialize git repository
git init

# Add all files
git add .

# Commit your changes
git commit -m "Initial portfolio commit"

# Add your GitHub repository as remote
git remote add origin https://github.com/<your-username>/<your-username>.github.io.git

# Push to GitHub
git branch -M main
git push -u origin main
```

Replace `<your-username>` with your actual GitHub username.

### Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** (gear icon)
3. Scroll down to **Pages** in the left sidebar
4. Under **Source**, select:
   - Branch: `main`
   - Folder: `/ (root)`
5. Click **Save**

### Step 4: Access Your Site

Your site will be live at: `https://<your-username>.github.io`

It may take a few minutes for the site to deploy. You'll see a green checkmark when it's ready.

## ✏️ Customization Guide

### Update Personal Information

1. **Edit index.html**:
   - Update name, title, and tagline in the hero section
   - Update the About Me content
   - Replace placeholder contact links (email, GitHub, LinkedIn)

2. **Add Your Projects**:
   - Update project descriptions in the projects section
   - Add GitHub repository links
   - Update project detail pages in the `portfolio/` folder

3. **Add Your Image** (optional):
   - Add a profile photo to `assets/images/`
   - Update the hero section to include your image

### Customize Colors

Edit the CSS variables in `assets/css/style.css`:

```css
:root {
    --accent-primary: #00d9ff;      /* Change to your preferred color */
    --accent-secondary: #7b2ff7;    /* Change to your preferred color */
}
```

### Add More Sections

You can add more sections by following the existing pattern:

```html
<section id="new-section" class="section-class">
    <div class="container">
        <h2 class="section-title">New Section</h2>
        <!-- Your content here -->
    </div>
</section>
```

## 📱 Mobile Navigation

The site includes a responsive hamburger menu for mobile devices. It automatically appears on screens smaller than 768px.

## 🎨 Color Scheme

- **Background**: Dark blue (#0a0e27)
- **Accent**: Neon cyan (#00d9ff) and purple (#7b2ff7)
- **Text**: White (#ffffff) with muted gray variations

## 🔧 Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Custom properties, Grid, Flexbox, animations
- **JavaScript (ES6+)** - Smooth scrolling, animations, form handling

## 📝 Contact Form

The contact form currently shows a notification. To make it functional:

1. Use a service like [Formspree](https://formspree.io/) or [EmailJS](https://www.emailjs.com/)
2. Replace the form submission logic in `assets/js/script.js`
3. Or add a backend API endpoint

Example with Formspree:

```html
<form action="https://formspree.io/f/your-form-id" method="POST">
    <!-- form fields -->
</form>
```

## 🖼️ Adding Images

Place your images in `assets/images/` and reference them:

```html
<img src="assets/images/your-image.jpg" alt="Description">
```

For project screenshots:
- Replace the `.screenshot-placeholder` divs in project detail pages
- Use actual screenshots of your projects

## 🎯 SEO Tips

1. Update the `<title>` and `<meta name="description">` tags in all HTML files
2. Add Open Graph tags for social media sharing:

```html
<meta property="og:title" content="Your Name - Portfolio">
<meta property="og:description" content="Your description">
<meta property="og:image" content="assets/images/og-image.jpg">
<meta property="og:url" content="https://yourusername.github.io">
```

## 🔗 Custom Domain (Optional)

To use a custom domain (e.g., `www.yourname.com`):

1. Purchase a domain from a registrar
2. Add a `CNAME` file to your repository root with your domain:
   ```
   www.yourname.com
   ```
3. Configure your domain's DNS settings:
   - Add CNAME record: `www` → `<your-username>.github.io`
4. Update the Custom domain setting in GitHub Pages settings

## 📄 License

This portfolio template is open source and free to use. Feel free to customize it for your own needs.

## 🤝 Contributing

If you find any issues or have suggestions for improvements, feel free to open an issue or submit a pull request.

## 📧 Support

If you need help with deployment or customization, feel free to reach out!

---

**Built with ❤️ using HTML, CSS, and JavaScript**
