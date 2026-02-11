# PromptLingo Support Center

A dedicated support website for PromptLingo mobile app users, designed to meet Apple App Store requirements.

## Features

- 📱 Mobile-responsive design
- 🎨 Professional branding matching the app
- 📧 Contact information and support options
- ❓ Comprehensive FAQ section
- ⏰ Support hours and response times
- 🔒 Privacy and security information

## Setup Instructions

### Option 1: GitHub Pages (Recommended)

1. **Create a new GitHub repository:**
   - Go to [GitHub](https://github.com) and create a new repository
   - Name it: `promptlingo-support`
   - Make it **Public** (required for GitHub Pages)
   - Don't initialize with README (we already have one)

2. **Upload files to GitHub:**
   ```bash
   # Navigate to the support directory
   cd /Users/user/Documents/promptLingoBuisnes/promptlingo-support
   
   # Initialize git repository
   git init
   git add .
   git commit -m "Initial commit - PromptLingo Support Center"
   
   # Add remote repository (replace YOUR_USERNAME)
   git remote add origin https://github.com/YOUR_USERNAME/promptlingo-support.git
   git branch -M main
   git push -u origin main
   ```

3. **Enable GitHub Pages:**
   - Go to your repository on GitHub
   - Click **Settings** tab
   - Scroll down to **Pages** section
   - Under **Build and deployment**, select **Deploy from a branch**
   - Source: **Deploy from a branch**
   - Branch: **main** and **/ (root)**
   - Click **Save**

4. **Get your URL:**
   - GitHub will build your site (takes 1-2 minutes)
   - Your support site will be available at: `https://YOUR_USERNAME.github.io/promptlingo-support`

### Option 2: Manual Upload

If you prefer not to use git:

1. Go to GitHub and create a new repository named `promptlingo-support`
2. Upload the files directly through the GitHub web interface
3. Enable GitHub Pages as described in step 3 above

## Apple App Store Compliance

This support page meets Apple's requirements:

✅ **Publicly accessible** - No login required  
✅ **Professional appearance** - Clean, responsive design  
✅ **Clear contact information** - Email and website support  
✅ **Comprehensive FAQ** - Answers to common questions  
✅ **Support hours** - Clear availability information  
✅ **Privacy information** - Data security details  

## Next Steps

1. **Deploy the support site** using the instructions above
2. **Update App Store Connect:**
   - Go to App Store Connect → Your App → App Information
   - Update **Support URL** to your new GitHub Pages URL
   - Example: `https://YOUR_USERNAME.github.io/promptlingo-support`

3. **Test the support site:**
   - Visit the URL to ensure it loads correctly
   - Test email link and other features
   - Check mobile responsiveness

## Customization

To customize the support site:

- **Colors:** Edit `style.css` and modify the color variables
- **Content:** Edit `index.html` to update text, links, and information
- **Contact:** Update email addresses and links in `index.html`
- **Branding:** Replace the logo icon or update colors to match your brand

## Support

If you need help with this support site:

- Email: support@promptlingo.ai
- Website: https://promptlingo.ai

---

**Note:** This support site is specifically designed for mobile app users and Apple App Store compliance. Your main app's support features remain available at https://promptlingo.ai/support for logged-in users.
