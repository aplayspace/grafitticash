# Graffiti Cash Website

This directory contains the static website for grafitticash.com.

## GitHub Pages Setup

To deploy this site using GitHub Pages:

1. **Push the website directory to GitHub**
   ```bash
   git add website/
   git commit -m "Add project showcase website"
   git push origin main
   ```

2. **Enable GitHub Pages**
   - Go to your repository on GitHub
   - Navigate to Settings > Pages
   - Under "Source", select "Deploy from a branch"
   - Select branch: `main` and folder: `/website`
   - Click Save

3. **Configure Custom Domain (grafitticash.com)**
   - In the same Pages settings, under "Custom domain", enter: `grafitticash.com`
   - Click Save
   - In your GoDaddy DNS settings, add these records:
     - Type: `A`, Name: `@`, Value: `185.199.108.153`
     - Type: `A`, Name: `@`, Value: `185.199.109.153`
     - Type: `A`, Name: `@`, Value: `185.199.110.153`
     - Type: `A`, Name: `@`, Value: `185.199.111.153`
     - Type: `CNAME`, Name: `www`, Value: `yourusername.github.io`

4. **Wait for DNS propagation** (can take up to 24 hours)

## Local Development

To preview the site locally:
```bash
cd website
python3 -m http.server 8000
# Then open http://localhost:8000 in your browser
```

## Customization

- Edit `index.html` to update content
- Edit `styles.css` to change styling
- Add your whitepaper PDF to the website directory
- Update the GitHub repository link in index.html
