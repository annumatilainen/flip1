# Deployment Guide: GitHub Pages & Vercel

Your video is now configured for autoplay, loop, muted, and no controls. Here's how to deploy it to both GitHub Pages and Vercel.

## 📁 Current Setup
- Video file: `Flip1 setup eng.mp4`
- Main page: `video-player.html`
- Embed version: `video-embed.html`
- Settings: Autoplay ✅ Loop ✅ Muted ✅ No Controls ✅

## 🚀 Method 1: GitHub Pages (Recommended for simplicity)

### Step 1: Create GitHub Repository
1. Go to [github.com](https://github.com) and sign in
2. Click "New repository" (green button)
3. Repository name: `fixably-video` (or any name you prefer)
4. Make it **Public** (required for free GitHub Pages)
5. Check "Add a README file"
6. Click "Create repository"

### Step 2: Upload Your Files
**Option A: Web Interface (Easiest)**
1. In your new repository, click "uploading an existing file"
2. Drag and drop ALL files from your folder:
   - `Flip1 setup eng.mp4`
   - `video-player.html`
   - `video-embed.html`
   - `README.md`
   - `DEPLOYMENT.md`
3. Commit message: "Add video player files"
4. Click "Commit changes"

**Option B: Git Commands (if you have Git installed)**
```bash
git clone https://github.com/YOUR_USERNAME/fixably-video.git
cd fixably-video
# Copy all your files to this folder
git add .
git commit -m "Add video player files"
git push origin main
```

### Step 3: Enable GitHub Pages
1. In your repository, go to "Settings" tab
2. Scroll down to "Pages" in the left sidebar
3. Under "Source", select "Deploy from a branch"
4. Branch: "main" (or "master")
5. Folder: "/ (root)"
6. Click "Save"

### Step 4: Access Your Video
After 2-5 minutes, your video will be live at:
- **Main page**: `https://YOUR_USERNAME.github.io/fixably-video/video-player.html`
- **Embed version**: `https://YOUR_USERNAME.github.io/fixably-video/video-embed.html`

---

## ⚡ Method 2: Vercel (Recommended for speed)

### Step 1: Prepare Files
Make sure all your files are in one folder on your computer.

### Step 2: Deploy to Vercel
**Option A: Drag & Drop (Easiest)**
1. Go to [vercel.com](https://vercel.com)
2. Sign up/login (can use GitHub account)
3. Click "Add New..." → "Project"
4. Drag your entire folder to the upload area
5. Project name: `fixably-video`
6. Click "Deploy"

**Option B: GitHub Integration**
1. Push your files to GitHub first (see Method 1, Steps 1-2)
2. Go to [vercel.com](https://vercel.com) and login
3. Click "Add New..." → "Project"
4. Import your GitHub repository
5. Click "Deploy"

### Step 3: Access Your Video
Immediately after deployment:
- **Main page**: `https://your-project-name.vercel.app/video-player.html`
- **Embed version**: `https://your-project-name.vercel.app/video-embed.html`

---

## 🔗 Integration with Webflow

Once deployed, integrate with your Webflow site:

### Method 1: Direct Link
Add a button in Webflow:
```
Link URL: https://your-domain/video-player.html
Target: New Tab
```

### Method 2: Iframe Embed (Recommended)
Use Webflow's Embed component:
```html
<iframe 
    src="https://your-domain/video-embed.html" 
    width="100%" 
    height="400" 
    frameborder="0" 
    allowfullscreen
    style="border-radius: 8px;">
</iframe>
```

### Method 3: Background Video Style
For a more integrated look, use CSS in Webflow:
```html
<div style="position: relative; width: 100%; height: 400px; overflow: hidden; border-radius: 8px;">
    <iframe 
        src="https://your-domain/video-embed.html" 
        width="100%" 
        height="100%" 
        frameborder="0"
        style="position: absolute; top: 0; left: 0;">
    </iframe>
</div>
```

---

## 📱 Mobile Optimization

Your video is already optimized for mobile with:
- `playsinline` attribute (prevents fullscreen on iOS)
- `muted` attribute (required for autoplay on mobile)
- Responsive design
- Touch-friendly interface

---

## 🔧 Troubleshooting

### Video Won't Autoplay
- **Cause**: Browser autoplay policies
- **Solution**: Already handled with `muted` attribute and fallback JavaScript

### Video Too Large/Slow
- **Compress your video**: Use HandBrake or online tools
- **Recommended settings**:
  - Resolution: 1280x720 (720p)
  - Bitrate: 1-2 Mbps
  - Format: MP4 (H.264)

### GitHub Pages Not Working
- Wait 5-10 minutes after enabling
- Check repository is public
- Verify files are in root directory

### Vercel Deployment Issues
- Ensure all files are in the same folder
- Check file names match exactly (case-sensitive)

---

## 🎯 Next Steps

1. **Choose your deployment method** (GitHub Pages or Vercel)
2. **Deploy your files** following the steps above
3. **Test the video** on desktop and mobile
4. **Integrate with Webflow** using iframe embed
5. **Monitor performance** and user engagement

## 📊 Performance Tips

- **CDN**: Both GitHub Pages and Vercel include CDN automatically
- **Caching**: Videos will be cached for faster loading
- **Compression**: Consider compressing your video if it's over 50MB

Your autoplay, looping, muted video is now ready for deployment! 🎉
