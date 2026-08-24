# Shreya Gaur — Film Portfolio

A clean, minimalist portfolio website for showcasing short films, production credits, and creative work.

## 🚀 Deploy to GitHub Pages

### Quick Setup (5 minutes)

1. **Create a GitHub account** (if she doesn't have one): [github.com](https://github.com)

2. **Create a new repository**:
   - Go to [github.com/new](https://github.com/new)
   - Name it: `shreyagaur.github.io` (replace `shreyagaur` with her actual GitHub username)
   - Set it to **Public**
   - Click "Create repository"

3. **Upload the files**:
   - Click "uploading an existing file" on the empty repo page
   - Drag all 4 files (`index.html`, `style.css`, `script.js`, `README.md`) into the upload area
   - Click "Commit changes"

4. **Enable GitHub Pages**:
   - Go to Settings → Pages
   - Under "Source", select `main` branch
   - Click Save
   - Your site will be live at `https://shreyagaur.github.io` within a few minutes!

### Custom Domain (Optional)
- Buy a domain (e.g., `shreyagaur.com`) from Namecheap, Google Domains, etc.
- In repo Settings → Pages → Custom domain, enter the domain
- Add a CNAME record with your domain registrar pointing to `shreyagaur.github.io`

## ✏️ Customization

### Adding Film Videos
Replace the placeholder thumbnails with embedded videos. In `index.html`, swap the `.film-placeholder` div with:

```html
<iframe 
    src="https://player.vimeo.com/video/YOUR_VIDEO_ID" 
    style="width: 100%; height: 100%; border: none;"
    allow="autoplay; fullscreen"
></iframe>
```

Or for YouTube:
```html
<iframe 
    src="https://www.youtube.com/embed/YOUR_VIDEO_ID" 
    style="width: 100%; height: 100%; border: none;"
    allow="autoplay; encrypted-media"
></iframe>
```

### Adding a Profile Photo
Replace the `.about-image-placeholder` div with:
```html
<img src="your-photo.jpg" alt="Shreya Gaur" style="width: 100%; border-radius: 20px; object-fit: cover; aspect-ratio: 3/4;">
```
Upload the image to the same repo folder.

### Changing Colors
Edit `style.css` and modify the `:root` variables:
- `--color-accent`: Main pink tone
- `--color-purple`: Purple accent
- `--color-bg`: Background (dark)

## 📁 File Structure

```
shreya-portfolio/
├── index.html    ← Main page
├── style.css     ← All styling
├── script.js     ← Animations & interactions
└── README.md     ← This file
```

## 📱 Features
- Fully responsive (mobile, tablet, desktop)
- Smooth scroll animations
- Dark theme with pink/purple palette
- SEO-friendly semantic HTML
- Fast loading (no build step, pure HTML/CSS/JS)
- Accessible navigation
