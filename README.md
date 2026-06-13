# 🎂 Birthday Surprise Website

A beautiful, interactive birthday surprise website ready for Vercel hosting.

## 📁 Project Structure

```
my-website/
├── index.html                 # Main entry point (Passcode Lock Page)
├── birthday-surprise.html     # Envelope & Messages Page
├── birthday-gift.html         # Gift Animation Page
├── birthday-gift-style.css    # Styling for gift page
├── birthday-gift-script.js    # Scripts for gift page
├── vercel.json               # Vercel configuration
├── .gitignore                # Git ignore rules
├── images/                   # Image assets folder
│   ├── photo1.jpeg          # Photo for lock screen
│   ├── photo2.jpeg          # Cake/birthday photo
│   ├── flag1.png            # Decoration flags
│   ├── hat.png              # Party hat
│   └── gift-pic.png         # Gift image
└── README.md                # This file
```

## 🚀 Quick Start

### Prerequisites
- Node.js (optional, for local testing)
- A Vercel account (vercel.com)

### Installation & Deployment

1. **Prepare your images:**
   - Create an `images/` folder in the root directory
   - Add your images:
     - `photo1.jpeg` - Portrait for lock screen
     - `photo2.jpeg` - Birthday cake/main image
     - `flag1.png` - Decoration flags (350x350px recommended)
     - `hat.png` - Party hat icon (130x130px recommended)
     - `gift-pic.png` - Gift picture (280x220px recommended)

2. **Deploy to Vercel:**

   **Option A: Using Vercel CLI**
   ```bash
   npm i -g vercel
   vercel
   ```

   **Option B: GitHub Integration**
   - Push this folder to GitHub
   - Go to vercel.com → Import Project
   - Select your repository and deploy

   **Option C: Direct Upload**
   - Go to vercel.com
   - Click "Add New" → "Project"
   - Upload this folder

3. **Your site will be live at:** `https://your-project-name.vercel.app`

## 📄 Pages

### 1. **index.html** - Lock Screen
- Passcode protected entry
- Displays a photo
- Correct code: `1306` (you can change this in the script)
- After correct code, shows birthday message

### 2. **birthday-surprise.html** - Envelope & Messages
- Clickable envelope animation
- Multi-page letter experience
- Beautiful gradient backgrounds
- Floating heart animations

### 3. **birthday-gift.html** - Gift Animation
- Large "Happy Birthday" animated text
- Interactive heart cursor effect
- Gift display section
- Responsive design with animations

## 🎨 Customization

### Change Passcode (index.html)
Find this line in the script:
```javascript
const correctPass = "1306";
```
Change `"1306"` to your desired 4-digit code.

### Edit Messages
- **Lock screen**: Change the name in index.html `<h2> Happy Birthday Dumbo</h2>`
- **Surprise page**: Edit the card and letter content in birthday-surprise.html
- **Hint text**: Change the hint in index.html

### Colors & Styles
Each HTML file has embedded CSS you can customize:
- Background gradients
- Font colors
- Animation speeds
- Button styling

## 🖼️ Image Specifications

| Image | Size | Format | Purpose |
|-------|------|--------|---------|
| photo1.jpeg | 220x220px | JPEG | Lock screen portrait |
| photo2.jpeg | 230px width | JPEG | Birthday cake/main image |
| flag1.png | 350x350px | PNG | Decoration flags |
| hat.png | 130x130px | PNG | Party hat decoration |
| gift-pic.png | 280x220px | PNG | Gift display image |

## 🔧 Environment Variables

No environment variables are required for this static site.

## 📱 Responsive Design

The website is fully responsive and works on:
- Desktop (1920px and above)
- Tablet (768px - 1024px)
- Mobile (320px - 767px)

## 🎭 Features

✨ **Animated Entrance** - Keyframe animations for letters popping in
❤️ **Floating Hearts** - Beautiful heart cursor effect
🎨 **Gradient Backgrounds** - Modern, colorful gradients
📱 **Fully Responsive** - Works perfectly on all devices
🔐 **Passcode Lock** - Interactive security feature
💌 **Envelope Animation** - Click to open interactive envelope
✉️ **Multi-page Experience** - Smooth page transitions

## 🐛 Troubleshooting

### Images not showing?
- Ensure the `images/` folder exists in your root directory
- Check that image filenames match exactly (case-sensitive)
- Verify images are in supported formats (JPEG, PNG)

### Links not working after deployment?
- Make sure all HTML files are at the root level
- Clear your browser cache (Ctrl+Shift+Delete)

### Passcode not working?
- Make sure you modified the `correctPass` variable
- Remember it's a 4-digit code

## 📝 License

Feel free to customize and use this for your special someone!

## 💝 Tips

- Test all pages locally before deploying
- Preview on mobile to check responsiveness
- The heart cursor effect requires mouse movement
- Page transitions are smooth with CSS animations

---

**Ready to deploy?** Push to Vercel and share the link with your special person! 🎉
