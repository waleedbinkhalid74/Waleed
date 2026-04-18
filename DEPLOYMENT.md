# GitHub Pages Deployment Guide

This guide will help you deploy your personal website to GitHub Pages.

## Prerequisites

- A GitHub account
- Git installed locally
- Your repository pushed to GitHub

## Deployment Steps

### 1. Create a GitHub Repository

1. Go to [GitHub](https://github.com/new)
2. Create a new repository with your desired name (e.g., `personal-website` or `portfolio`)
3. Do **NOT** initialize with README, .gitignore, or license

### 2. Push Your Code

In your local repository directory, run:

```bash
# Add GitHub remote
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

# Rename branch to main (if needed)
git branch -M main

# Push code
git push -u origin main
```

Replace `YOUR_USERNAME` and `YOUR_REPO_NAME` with your actual GitHub username and repository name.

### 3. Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** (gear icon)
3. In the left sidebar, click **Pages**
4. Under "Source", select:
   - **Deploy from a branch**
   - Branch: `main`
   - Folder: `/ (root)`
5. Click **Save**

### 4. GitHub Actions Workflow

The repository includes an automated GitHub Actions workflow (`.github/workflows/deploy.yml`) that will:
- Automatically trigger on every push to `main` or `master` branch
- Build and deploy your site to GitHub Pages
- Deploy on pull requests (optional)

The workflow handles all deployment steps automatically!

### 5. Access Your Website

Your site will be live at:

**Default GitHub Pages URL:**
```
https://YOUR_USERNAME.github.io/YOUR_REPO_NAME
```

**Example:**
```
https://waleedbinkhalid.github.io/personal-website
```

## Custom Domain (Optional)

To use a custom domain:

1. Purchase a domain from a registrar (Namecheap, GoDaddy, etc.)
2. In your GitHub repository Settings → Pages
3. Under "Custom domain", enter your domain name
4. GitHub will create a `CNAME` file automatically
5. Configure your domain registrar's DNS:
   - Add an `A` record pointing to GitHub's IP: `185.199.108.153`
   - Or add a `CNAME` record pointing to `YOUR_USERNAME.github.io`

See [GitHub's custom domain guide](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site) for detailed instructions.

## How the Workflow Works

The `.github/workflows/deploy.yml` file:
1. **Triggers** on pushes to `main` or `master` branch
2. **Checks out** your code
3. **Configures** GitHub Pages
4. **Uploads** all files as build artifact
5. **Deploys** to GitHub Pages

You don't need to do anything manually—just push to main!

## Troubleshooting

### Site not showing up after push

1. Check the **Actions** tab in your repository
2. Click the failed workflow to see error logs
3. Common issues:
   - Repository is private (make it public or enable GitHub Pages for private repos)
   - Branch name is not `main` or `master`
   - Workflow file is not properly configured

### Custom domain issues

1. Verify DNS propagation at [MXToolbox](https://mxtoolbox.com/dns)
2. Wait 5-10 minutes for changes to propagate
3. Clear browser cache (Ctrl+Shift+Delete)

### 404 errors

- Ensure all file paths are relative (no leading `/`)
- Check that CSS and JS files exist
- Verify file names match exactly (case-sensitive on Linux servers)

## Update Your Site

Simply make changes locally and push:

```bash
git add .
git commit -m "Update website"
git push
```

GitHub Actions will automatically deploy your changes within 1-2 minutes!

## Resources

- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [GitHub Pages Troubleshooting](https://docs.github.com/en/pages/getting-started-with-github-pages/troubleshooting-common-issues-with-github-pages)
