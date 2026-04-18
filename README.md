# Personal Portfolio Website

A professional, minimalist portfolio website designed for C++ developers and software engineers.

## Features

- **Clean & Modern Design**: Sober code-editor aesthetics suitable for technical professionals
- **Light/Dark Theme Toggle**: Configurable theme with localStorage persistence
- **Responsive Layout**: Works seamlessly on desktop, tablet, and mobile devices
- **Automated GitHub Pages Deployment**: Automatic CI/CD with GitHub Actions
- **No Dependencies**: Pure HTML and CSS (no build tools required)
- **Professional Sections**:
  - About
  - Projects
  - Skills
  - Contact

## Getting Started

### Local Development

1. Clone the repository:
   ```bash
   git clone https://github.com/XXXXXXX/XXXXXXX.git
   cd XXXXXXX
   ```

2. Open `index.html` in your browser or use a local server:
   ```bash
   # Using Python 3
   python -m http.server 8000

   # Using Python 2
   python -m SimpleHTTPServer 8000

   # Using Node.js (http-server)
   npx http-server
   ```

3. Visit `http://localhost:8000` in your browser

## Customization

Replace all `XXXXXXX` placeholders in:
- `index.html` - Fill in your name, description, projects, and contact info
- `styles.css` - Adjust colors using CSS variables in `:root` section

### CSS Variables (for customization)

```css
--primary-color: #1e1e1e;        /* Dark background */
--secondary-color: #2d2d2d;      /* Card background */
--accent-color: #0066cc;         /* Accent blue */
--text-primary: #ffffff;         /* Main text */
--text-secondary: #b0b0b0;       /* Muted text */
--border-color: #404040;         /* Borders */
```

## Deploying to GitHub Pages

**Automated Deployment with GitHub Actions** ✨

This project includes a GitHub Actions workflow (`.github/workflows/deploy.yml`) that automatically deploys your site to GitHub Pages whenever you push to the `main` or `master` branch.

### Quick Setup

1. Create a repository on GitHub
2. Push your code:
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
   git branch -M main
   git push -u origin main
   ```

3. Enable GitHub Pages in Settings:
   - Go to **Settings** → **Pages**
   - Select **Deploy from a branch**
   - Branch: `main`, Folder: `/ (root)`
   - Click **Save**

4. GitHub Actions will automatically deploy your site!

Your site will be live at: `https://YOUR_USERNAME.github.io/YOUR_REPO_NAME`

### Detailed Deployment Guide

For complete setup instructions, including custom domain configuration and troubleshooting, see [DEPLOYMENT.md](DEPLOYMENT.md).

## Project Structure

```
.
├── index.html                  # Main HTML file
├── styles.css                  # Styling (responsive design included)
├── .gitignore                  # Git ignore rules
├── README.md                   # This file
├── DEPLOYMENT.md               # Detailed deployment guide
├── .github/
│   └── workflows/
│       └── deploy.yml          # GitHub Actions workflow for auto-deployment
└── assets/                     # (Optional) For images, documents, etc.
    ├── images/
    ├── cv.pdf
    └── resume.pdf
```

## Tips for Content

- **Projects**: Link to GitHub repositories, live demos, or detailed project pages
- **Skills**: Organize by categories (Languages, Technologies, Tools)
- **Contact**: Include email, GitHub, LinkedIn, and other relevant links
- **About**: Write a compelling summary of your background and interests

## Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers

## License

XXXXXXX

## Contact

XXXXXXX
