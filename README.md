# Video Hosting Solution for Webflow

This solution allows you to host your own videos and embed them in your Webflow website (flip1.com).

## Files Included

1. **video-player.html** - Full-featured video page with controls and branding
2. **video-embed.html** - Minimal embed version for iframes
3. **README.md** - This setup guide

## Quick Setup

### Step 1: Prepare Your Video Files

1. Place your video file(s) in the same directory as the HTML files
2. Rename your main video to `your-video.mp4` or update the file name in the HTML
3. (Optional) Add a thumbnail image named `video-thumbnail.jpg`

### Step 2: Customize the Content

Edit the HTML files to match your branding:

- Update the title and description in `video-player.html`
- Change colors in the CSS (look for `#667eea` and `#764ba2`)
- Modify the video description text

### Step 3: Choose Your Hosting Method

## Hosting Options

### Option 1: GitHub Pages (Free)
1. Create a new GitHub repository
2. Upload all files to the repository
3. Enable GitHub Pages in repository settings
4. Your video will be available at: `https://yourusername.github.io/repository-name/video-player.html`

### Option 2: Netlify (Free)
1. Go to [netlify.com](https://netlify.com)
2. Drag and drop your folder to deploy
3. Get your custom URL instantly

### Option 3: Your Own Web Hosting
1. Upload files to your web server via FTP/cPanel
2. Access via your domain: `https://yourdomain.com/video-player.html`

### Option 4: Cloud Storage (AWS S3, Google Cloud, etc.)
1. Upload files to your cloud storage bucket
2. Enable static website hosting
3. Set appropriate permissions for public access

## Integration with Webflow

### Method 1: Direct Link
Add a button or link in Webflow that opens your video page:
```
Link URL: https://your-hosting-url.com/video-player.html
Target: New Tab (recommended)
```

### Method 2: Iframe Embed
Use the embed component in Webflow:
```html
<iframe 
    src="https://your-hosting-url.com/video-embed.html" 
    width="100%" 
    height="500" 
    frameborder="0" 
    allowfullscreen>
</iframe>
```

### Method 3: Modal/Lightbox
1. Add a trigger button in Webflow
2. Create a modal interaction
3. Embed the video iframe inside the modal

## Video File Optimization

For best performance, optimize your videos:

### Recommended Settings:
- **Format**: MP4 (H.264)
- **Resolution**: 1920x1080 (1080p) or 1280x720 (720p)
- **Bitrate**: 2-5 Mbps for 1080p, 1-3 Mbps for 720p
- **Frame Rate**: 30fps or 24fps

### Tools for Compression:
- **HandBrake** (free) - Great for batch processing
- **FFmpeg** (command line) - Most flexible
- **Online tools** - CloudConvert, Online-Convert

### Example FFmpeg command:
```bash
ffmpeg -i input.mp4 -c:v libx264 -crf 23 -preset medium -c:a aac -b:a 128k output.mp4
```

## Customization Options

### Branding Colors
In the CSS, update these color values:
```css
/* Primary gradient */
background: linear-gradient(135deg, #YOUR_COLOR_1 0%, #YOUR_COLOR_2 100%);

/* Button color */
background: #YOUR_BRAND_COLOR;
```

### Video Controls
You can customize the control buttons by editing the JavaScript functions:
- `playPause()` - Play/pause functionality
- `restart()` - Restart video
- `toggleFullscreen()` - Fullscreen mode
- `downloadVideo()` - Download option

### Multiple Videos
To host multiple videos, you can:
1. Create separate HTML files for each video
2. Create a playlist system (requires additional JavaScript)
3. Use URL parameters to dynamically load different videos

## Security Considerations

### Protecting Your Videos
1. **Hotlinking Protection**: Configure your server to prevent other sites from embedding your videos
2. **Referrer Checking**: Only allow embeds from your Webflow domain
3. **Token-based Access**: For premium content, implement authentication

### Example .htaccess for hotlinking protection:
```apache
RewriteEngine on
RewriteCond %{HTTP_REFERER} !^$
RewriteCond %{HTTP_REFERER} !^http(s)?://(www\.)?flip1\.com [NC]
RewriteCond %{HTTP_REFERER} !^http(s)?://(www\.)?yourdomain\.com [NC]
RewriteRule \.(mp4|webm)$ - [F]
```

## Performance Tips

1. **Use a CDN**: Services like Cloudflare can speed up video delivery
2. **Multiple Formats**: Provide both MP4 and WebM for better browser support
3. **Progressive Loading**: Use `preload="metadata"` to load video info without the full file
4. **Thumbnail Images**: Always provide poster images to improve perceived loading speed

## Troubleshooting

### Video Won't Play
- Check file path and name
- Ensure video format is supported (MP4 recommended)
- Verify server MIME types are configured correctly

### Slow Loading
- Compress your video files
- Use a CDN or faster hosting
- Consider multiple quality options

### Mobile Issues
- Test on actual devices
- Ensure responsive design is working
- Check autoplay policies (most mobile browsers block autoplay)

## Support

For additional customization or issues:
1. Check browser console for error messages
2. Verify all file paths are correct
3. Test video files in a standard video player first
4. Ensure your hosting service supports video streaming

## Next Steps

1. Upload your video file and rename it to `your-video.mp4`
2. Choose a hosting method and deploy your files
3. Test the video player thoroughly
4. Integrate with your Webflow site using one of the methods above
5. Monitor performance and user engagement

Your video hosting solution is now ready! The responsive design will work great on all devices, and you have full control over the video experience.
# flip1
