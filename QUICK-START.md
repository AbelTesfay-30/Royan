# Quick Start Guide 🚀

Get your ROYAN FOODZONE website up and running in minutes!

## 📋 Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- Text editor (optional, for customization)
- Web hosting service (for deployment)

## 🎯 Local Testing

### Option 1: Direct Browser Open
1. Navigate to the project folder
2. Double-click `index.html`
3. The website will open in your default browser

### Option 2: Live Server (Recommended)
If you have VS Code with Live Server extension:
1. Right-click on `index.html`
2. Select "Open with Live Server"
3. Website opens with auto-reload on changes

## 🌐 Deployment Options

### Option 1: Netlify (Easiest)
1. Go to [netlify.com](https://netlify.com)
2. Drag and drop your project folder
3. Your site is live instantly!
4. Get a free subdomain: `yoursite.netlify.app`

### Option 2: GitHub Pages
1. Create a GitHub repository
2. Upload all files
3. Go to Settings → Pages
4. Select main branch
5. Your site is live at `username.github.io/repo-name`

### Option 3: Vercel
1. Go to [vercel.com](https://vercel.com)
2. Import your project
3. Deploy with one click
4. Get instant HTTPS and CDN

### Option 4: Traditional Hosting
Upload all files via FTP to any web hosting service:
- cPanel
- Hostinger
- Bluehost
- GoDaddy
- etc.

## 🎨 Customization Guide

### Change Colors
Edit `style.css` - CSS Variables section (lines 8-18):
```css
:root {
    --primary-color: #2d6a4f;    /* Main green */
    --secondary-color: #52b788;   /* Light green */
    --accent-color: #95d5b2;      /* Mint green */
    /* ... */
}
```

### Update Contact Information
Edit `index.html` - Search for:
- Phone: `0925063554`
- Email: `azaheltradingplc@gmail.com`
- Location: `Mekelle, Ethiopia`

### Change Images
Replace Unsplash URLs in `index.html`:
```html
<img src="YOUR-NEW-IMAGE-URL" alt="Description">
```

See `IMAGES-GUIDE.md` for all image locations.

### Modify Menu Items
Edit `index.html` - Menu Section (lines 150-300):
- Change dish names
- Update prices
- Modify descriptions
- Add/remove items

### Update Opening Hours
Edit `index.html` - Footer Section:
```html
<p>Monday - Sunday</p>
<p>8:00 AM - 11:00 PM</p>
```

## 📱 Testing Responsiveness

### Browser DevTools
1. Open website in browser
2. Press `F12` or `Ctrl+Shift+I`
3. Click device toolbar icon
4. Test different screen sizes

### Recommended Test Sizes
- Mobile: 375px (iPhone)
- Tablet: 768px (iPad)
- Desktop: 1920px (Full HD)

## ✅ Pre-Launch Checklist

- [ ] Test all navigation links
- [ ] Verify contact information
- [ ] Test reservation form
- [ ] Check all images load
- [ ] Test on mobile device
- [ ] Test on tablet
- [ ] Test on desktop
- [ ] Verify menu filtering works
- [ ] Test testimonial slider
- [ ] Check back-to-top button
- [ ] Verify all hover effects
- [ ] Test form validation
- [ ] Check success modal

## 🐛 Troubleshooting

### Images Not Loading
- Check internet connection
- Verify Unsplash URLs are correct
- Try refreshing the page

### Menu Filter Not Working
- Check JavaScript is enabled
- Open browser console (F12) for errors
- Verify `script.js` is loaded

### Mobile Menu Not Opening
- Check JavaScript is enabled
- Test hamburger icon click
- Verify screen width is below 768px

### Form Not Submitting
- Check all required fields
- Verify phone number format
- Look for validation errors

## 📞 Support

For issues or questions:
- Email: azaheltradingplc@gmail.com
- Phone: 0925063554

## 🎉 You're Ready!

Your ROYAN FOODZONE website is now ready to go live. Open `index.html` and start exploring!

---

**Need help?** Check out:
- `README.md` - Full documentation
- `IMAGES-GUIDE.md` - Image reference guide
- Browser console (F12) - For debugging
