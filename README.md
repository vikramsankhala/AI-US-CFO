# AI for US CFOs – Training Program

A detailed training program website for **AI for US CFOs – Strategic & Operational Decision Intelligence**, designed for Netlify deployment.

## Contents

- **10 modules** with full content, labs, deliverables and simulations
- **Visuals**: flow diagrams, maturity model, timeline, portfolio table
- **Pricing** and delivery information
- **Responsive design** for desktop and mobile

## Deployment on Netlify

### Option 1: Drag and Drop

1. Go to [Netlify](https://app.netlify.com)
2. Drag this folder into the Netlify deploy area
3. Your site will be live in seconds

### Option 2: Git-based Deployment

1. Push this project to a Git repository (GitHub, GitLab, Bitbucket)
2. In Netlify: **Add new site** → **Import an existing project**
3. Connect your repository
4. Build settings:
   - **Build command:** (leave empty)
   - **Publish directory:** `.` (root)
5. Deploy

### Option 3: Netlify CLI

```bash
npm install -g netlify-cli
netlify login
netlify deploy --prod
```

## Project Structure

```
AI For US CFOs/
├── index.html      # Main page with all content
├── styles.css      # Styling
├── script.js       # Interactivity
├── netlify.toml    # Netlify config
├── README.md       # This file
└── AI for US CFOs.md  # Original source document
```

## Customization

- **Colors**: Edit CSS variables in `:root` in `styles.css`
- **Content**: Edit `index.html` to update module text, pricing, etc.
- **Fonts**: Change Google Fonts link in `index.html` head
