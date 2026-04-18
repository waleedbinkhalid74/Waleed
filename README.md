# Personal Portfolio Website

A professional, minimalist portfolio website designed for C++ developers and software engineers.

## Features

- **Clean & Modern Design**: Sober aesthetics suitable for technical professionals
- **Responsive Layout**: Works seamlessly on desktop, tablet, and mobile devices
- **GitHub Pages Ready**: Easy deployment via GitHub Pages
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

### Method 1: Using `main` branch

1. Push your repository to GitHub:
   ```bash
   git remote add origin https://github.com/XXXXXXX/XXXXXXX.git
   git branch -M main
   git push -u origin main
   ```

2. Go to **Settings** → **Pages**
3. Under "Source", select `main` branch
4. Your site will be published at `https://XXXXXXX.github.io/XXXXXXX`

### Method 2: Using custom domain (optional)

1. Create a `CNAME` file in the root with your domain:
   ```
   example.com
   ```

2. Configure your domain's DNS settings to point to GitHub Pages
3. Your site will be hosted at your custom domain

## Project Structure

```
.
├── index.html          # Main HTML file
├── styles.css          # Styling (responsive design included)
├── .gitignore          # Git ignore rules
├── README.md           # This file
├── CNAME               # Custom domain (optional)
└── assets/             # (Optional) For images, documents, etc.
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
