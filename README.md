# John Doe | Creative Developer Portfolio

This is a modern, responsive, and dynamic portfolio website built with HTML, CSS, and JavaScript.

## 🚀 Running Locally

To run this project locally, simply start an HTTP server in this directory:

### Using Python:
```bash
python3 -m http.server 8000
```
Then navigate to `http://localhost:8000` in your web browser.

### Using Node.js (if `npx` is installed):
```bash
npx serve
```

## 🌍 Deployment Options

This project consists of static files (`index.html`, `style.css`, `main.js`), meaning it can be deployed for free on a variety of modern platforms.

### 1. Vercel (Recommended)
This project includes a `vercel.json` file.
1. Install Vercel CLI: `npm i -g vercel`
2. Run the deployment command:
   ```bash
   vercel --prod
   ```
3. Follow the prompts. Your site will be live in seconds!

### 2. Netlify
1. Drag and drop this folder onto the Netlify Drop webpage, OR
2. Install Netlify CLI: `npm i -g netlify-cli`
3. Run:
   ```bash
   netlify deploy --prod
   ```

### 3. Docker (VPS or Cloud VMs)
This project includes a `Dockerfile` powered by Nginx.
1. Build the image:
   ```bash
   docker build -t portfolio-site .
   ```
2. Run the container:
   ```bash
   docker run -p 8080:80 portfolio-site
   ```
3. Visit `http://localhost:8080`!

## ✨ Features
- Fully responsive design
- Custom interactive cursor
- Animated scroll and pre-loader
- Glassmorphism UI components
- Smooth page transitions and dynamic animations
