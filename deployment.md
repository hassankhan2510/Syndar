# Syndar Deployment & Repository Guide

## Repository Details
- **GitHub URL:** [https://github.com/hassankhan2510/Syndar.git](https://github.com/hassankhan2510/Syndar.git)
- **Primary Branch:** `main`

## Deployment
This landing page is automatically deployed to **Vercel**. 
Because it is a static HTML/CSS/JS site, any commit pushed to the `main` branch of the GitHub repository will instantly trigger a production build and update the live site.

### How to Update:
1. Make changes to `index.html`, `styles.css`, or `script.js`.
2. Commit the changes:
   ```bash
   git add .
   git commit -m "Your update message"
   ```
3. Push to GitHub:
   ```bash
   git push origin main
   ```
4. Vercel will automatically sync and deploy the new version within seconds.
