# 🐱 FUROCIOUS - Gunpla Gallery

A dark mecha-themed photo gallery for showcasing your Gunpla builds.

## Features

- **🎨 Dark Mecha Aesthetic** - Cockpit-inspired UI with neon cyan/magenta/orange accents
- **📸 Photo Gallery** - Filterable by category (Completed, In Progress, Backlog, Garage)
- **❤️ Favorites System** - Save your favorite builds (persists in localStorage)
- **🔍 Lightbox Viewer** - Full-screen image viewing with keyboard navigation
- **📋 Build Logs** - Expandable progress documentation per kit
- **📱 Responsive** - Works on mobile and desktop
- **🐱 Cat Supervisor Badge** - Because every good hangar needs quality assurance

## Gallery Categories

| Category | Description |
|----------|-------------|
| Completed | Finished builds ready for display |
| In Progress | Currently being built |
| Backlog | Future builds waiting in the queue |
| Garage | 1:1 scale builds (your FR-S!) |
| Favorites | Your starred items |

## Current Collection

### Completed
- HG RX-78-2 Gundam (Universal Century)
- HG Gundam Dynames (Gundam 00)
- Quality Supervisor (CAT Grade)

### In Progress
- HG Reborns Gundam (Gundam 00)

### Backlog
- MG RX-78-2 Gundam Ver. 3.0
- MG Gundam Dynames [Clear Color] - Gundam Base Limited
- MG Zeta Gundam Ver.Ka
- MG Unicorn Gundam
- HGUC Kshatriya

### Garage
- Scion FR-S (Turbocharged, Slammed)

## Deployment Options

### Option 1: Static Hosting (Netlify, Vercel, GitHub Pages)
1. Unzip `furocious-gallery.zip`
2. Upload the folder to your hosting provider
3. Done! It's a single HTML file with embedded CSS/JS

### Option 2: GitHub Pages
1. Create a new repo (e.g., `furocious-gallery`)
2. Extract zip contents to repo
3. Enable GitHub Pages in Settings
4. Your site will be live at `https://yourusername.github.io/furocious-gallery`

### Option 3: Netlify Drop
1. Go to https://app.netlify.com/drop
2. Drag and drop the `furocious-gallery` folder
3. Get your live URL instantly!

## Adding New Photos

1. Add images to the `assets/images/` folder
2. Edit `index.html` and add entries to the `galleryData` array:

```javascript
{
    id: 11, // Unique ID
    title: "Your Kit Name",
    subtitle: "Grade • Series",
    category: "completed", // or "in-progress", "backlog", "garage"
    grade: "MG", // HG, MG, RG, PG, etc.
    images: ["image1.jpg", "image2.jpg"],
    description: "Description of the build"
}
```

## Keyboard Shortcuts (Lightbox)

| Key | Action |
|-----|--------|
| `←` | Previous image |
| `→` | Next image |
| `Esc` | Close lightbox |

## Tech Stack

- Pure HTML/CSS/JavaScript (no frameworks required)
- Google Fonts (Orbitron, Exo 2)
- LocalStorage for favorites persistence

## Credits

- **Builder**: Furocious
- **Quality Assurance**: Fluffy Orange Supervisor
- **Design**: Mecha cockpit aesthetic with HUD elements

---

🚀 Built for sharing on r/Gunpla

*"Building at 1/144 & 1/1 scale"*
