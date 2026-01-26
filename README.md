# Hoo (Paul) Kang - Personal Website

A clean, modern personal website inspired by Tim Ferriss's blog design philosophy. Built with semantic HTML, modern CSS, and vanilla JavaScript for optimal performance.

## 🚀 Live Site
[hookang.com](https://hookang.com)

## ✨ Features

- **Single-page design** - All content accessible on one page
- **Responsive layout** - Optimized for desktop, tablet, and mobile
- **Fast loading** - No external frameworks, minimal dependencies
- **SEO optimized** - Semantic HTML and meta tags
- **Smooth animations** - Subtle fade-in effects and hover states
- **Clean typography** - Using Crimson Pro and Work Sans fonts

## 📁 Project Structure

```
.
├── index.html          # Main HTML file with embedded CSS and JS
├── CNAME              # Custom domain configuration
└── README.md          # This file
```

## 🌐 Deployment to GitHub Pages

### Step 1: Create GitHub Repository

1. Go to [GitHub](https://github.com) and create a new repository
2. Name it `hookang.com` (or any name you prefer)
3. Make it public
4. Don't initialize with README (we already have files)

### Step 2: Push Your Code

```bash
# Initialize git in your project folder
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit: Personal website"

# Add remote (replace USERNAME with your GitHub username)
git remote add origin https://github.com/USERNAME/hookang.com.git

# Push to GitHub
git branch -M main
git push -u origin main
```

### Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** → **Pages**
3. Under "Source", select **main** branch
4. Click **Save**
5. Your site will be published at `https://USERNAME.github.io/hookang.com/`

### Step 4: Configure Custom Domain

#### A. Update DNS Settings (at your domain registrar)

Add these DNS records for `hookang.com`:

**For apex domain (hookang.com):**
```
Type: A
Name: @
Value: 185.199.108.153

Type: A
Name: @
Value: 185.199.109.153

Type: A
Name: @
Value: 185.199.110.153

Type: A
Name: @
Value: 185.199.111.153
```

**For www subdomain (optional but recommended):**
```
Type: CNAME
Name: www
Value: USERNAME.github.io
```

#### B. Configure in GitHub

1. Go to repository **Settings** → **Pages**
2. Under "Custom domain", enter: `hookang.com`
3. Click **Save**
4. Wait 5-10 minutes for DNS propagation
5. Check **Enforce HTTPS** once available (recommended)

## 🔧 Customization Guide

### Update Your Information

1. **Name**: Change "Hoo (Paul) Kang" in the `<h1>` tag
2. **Tagline**: Update the `<p class="tagline">` content
3. **About Me**: Edit the content in the `.about-content` section
4. **Profile Image**: Replace `<div class="profile-image">HK</div>` initials

### Add Profile Photo

Replace the placeholder div with an actual image:

```html
<!-- Replace this: -->
<div class="profile-image">HK</div>

<!-- With this: -->
<img src="your-photo.jpg" alt="Hoo Kang" class="profile-image" style="object-fit: cover;">
```

### Update Amazon Affiliate Links

Replace `tag=youraffiliateID` in all Amazon links with your actual Amazon Associates ID.

Example:
```html
<!-- Before -->
href="https://www.amazon.com/s?k=mechanical+keyboard&tag=youraffiliateID"

<!-- After -->
href="https://www.amazon.com/s?k=mechanical+keyboard&tag=hookang-20"
```

### Add More Social Links

In the `.social-links` section, add more links:

```html
<a href="https://github.com/yourusername" target="_blank" class="social-link">GitHub</a>
<a href="https://twitter.com/yourusername" target="_blank" class="social-link">Twitter</a>
<a href="mailto:your@email.com" class="social-link">Email</a>
```

### Change Colors

Edit the CSS variables at the top of the `<style>` section:

```css
:root {
    --accent-primary: #2563eb;  /* Change to your preferred color */
    --accent-hover: #1d4ed8;    /* Darker shade for hover */
}
```

### Add Blog Posts (When Ready)

Replace the `.blog-placeholder` section with actual blog content:

```html
<div class="blog-posts">
    <article class="blog-post">
        <h3><a href="post1.html">Your First Blog Post Title</a></h3>
        <p class="post-date">January 15, 2026</p>
        <p>Brief excerpt from your blog post...</p>
    </article>
</div>
```

## 📊 Analytics (Optional)

Add Google Analytics by inserting this before `</head>`:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

## 🎨 Design Philosophy

This site follows Tim Ferriss's blog aesthetic principles:
- **Content-first**: Clear hierarchy with focus on readability
- **Clean typography**: Serif headlines with sans-serif body text
- **Generous spacing**: Breathing room for better comprehension
- **Minimal distractions**: No unnecessary elements or animations
- **Professional tone**: Serious but approachable

## 🛠️ Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with CSS Grid and Flexbox
- **Vanilla JavaScript** - Lightweight interactivity
- **Google Fonts** - Crimson Pro & Work Sans
- **GitHub Pages** - Free hosting

## 📝 To-Do List

- [ ] Add actual profile photo
- [ ] Set up Amazon Associates account and update links
- [ ] Add email contact form or mailto link
- [ ] Create first blog post
- [ ] Add Google Analytics
- [ ] Set up email newsletter (optional)
- [ ] Add photography portfolio section (optional)

## 📄 License

© 2026 Hoo (Paul) Kang. All rights reserved.

## 🤝 Support

For questions or issues, feel free to reach out via [LinkedIn](https://www.linkedin.com/in/hookang/).

---

**Pro Tips:**
- Test your site locally before pushing to GitHub
- Always commit with descriptive messages
- Update content regularly to keep it fresh
- Monitor your Amazon affiliate dashboard for link performance
- Consider adding an RSS feed once you start blogging
