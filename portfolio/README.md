# Rhey Marc Ibañez - Educational Tour Portfolio

A modern, responsive online portfolio showcasing educational tour experiences, certificates, photos, and journals.

## Features

- **Modern UI/UX**: Dark/Light mode, smooth animations, glassmorphism effects
- **Responsive Design**: Works perfectly on desktop, tablet, and mobile
- **Interactive Gallery**: Filter by company + Lightbox viewer
- **Expandable Journals**: Full journal entries in modal popups
- **Certificates**: View and download participation certificates
- **Contact Form**: Interactive contact section
- **Smooth Navigation**: Fixed navbar with active section highlighting

## Project Structure

```
portfolio/
├── index.html
├── style.css
├── script.js
├── images/
│   ├── profile.jpg
│   ├── pldt_group.jpg
│   ├── vitro_lobby.jpg
│   ├── jairosoft_group.jpg
│   ├── presentation.jpg
│   ├── jairosoft_sign.jpg
│   ├── certificate_pldt.jpg
│   └── certificate_jairosoft.jpg
└── README.md
```

## Deploy to Vercel (No Expiration)

### Option 1: Vercel CLI (Recommended)

1. Install Vercel CLI:
   ```bash
   npm i -g vercel
   ```

2. Login:
   ```bash
   vercel login
   ```

3. Navigate to the portfolio folder and deploy:
   ```bash
   cd portfolio
   vercel
   ```

4. Follow the prompts. Your site will be live at a permanent URL like `https://your-project.vercel.app`

### Option 2: Vercel Dashboard (Drag & Drop)

1. Go to [vercel.com](https://vercel.com) and sign up/login
2. Click "Add New Project"
3. Drag and drop the entire `portfolio` folder
4. Deploy — Vercel will detect it as a static site

### Option 3: GitHub + Vercel

1. Push this folder to a GitHub repository
2. Import the repo on Vercel
3. Deploy automatically

## Customization

- Replace images in the `images/` folder with your own photos
- Update content in `index.html` (bio, journal entries, contact info)
- Modify colors in `style.css` under `:root`
- The motto, name, and all text can be easily edited

## Local Preview

Simply open `index.html` in any modern browser, or use a local server:

```bash
# Using Python
python -m http.server 8000

# Using Node.js (npx)
npx serve .
```

---

Built with pure HTML, CSS, and JavaScript — no frameworks needed.
Perfect for student portfolios and educational tour documentation.
