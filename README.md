# PDFCraft - Professional PDF Merger & Splitter

PDFCraft is a high-performance, production-ready web application for merging and splitting PDF files. It works entirely in the browser, ensuring your documents never leave your computer, providing maximum privacy and security.

![PDFCraft Banner](https://images.unsplash.com/photo-1568667256549-094345857637?auto=format&fit=crop&q=80&w=1200&h=400)

## 🚀 Features

- **PDF Merger**
  - Upload multiple PDF files.
  - Drag-and-drop to reorder files.
  - Lightning-fast client-side merging.
  - Download merged PDF instantly.
- **PDF Splitter**
  - Split by custom page ranges (e.g., 1-3, 5, 8-10).
  - Extract every page into separate PDF files.
  - Automatic zip-like download behavior (multiple file triggers).
- **Security & Privacy**
  - 100% Client-side processing.
  - No server uploads, no backend required.
  - Works offline once loaded.
- **Modern UI/UX**
  - Sleek Dark Mode design with Glassmorphism.
  - Responsive layout (Mobile & Desktop).
  - Real-time progress indicators.
  - Toast notifications for success/error states.

## 🛠️ Tech Stack

- **Frontend**: HTML5, CSS3, Vanilla JavaScript (ES6+).
- **Styling**: Bootstrap 5 + Custom Modern CSS.
- **PDF Engine**: [pdf-lib](https://pdf-lib.js.org/) (High-performance JS library).
- **Utilities**: [SortableJS](https://sortablejs.github.io/Sortable/) (For drag-and-drop).
- **Icons**: Bootstrap Icons.

## 💻 How to Run Locally

Since this is a client-side application, you can run it in several ways:

### Option 1: Direct Open
1. Download or clone the repository.
2. Open `index.html` in any modern web browser (Chrome, Firefox, Edge, Safari).

### Option 2: Live Server (Recommended for Development)
If you have VS Code, use the "Live Server" extension:
1. Open the project folder in VS Code.
2. Click "Go Live" in the bottom right corner.

### Option 3: Python Simple Server
If you have Python installed, run this in the project root:
```bash
python -m http.server 8000
```
Then visit `http://localhost:8000`.

## 📦 Deployment Guide

### GitHub Pages (Free & Recommended)
1. Initialize a Git repository in the folder:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: PDFCraft Launch"
   ```
2. Create a new repository on GitHub.
3. Push your code:
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/pdf-tool.git
   git branch -M main
   git push -u origin main
   ```
4. Go to **Settings > Pages** in your GitHub repo.
5. Select the `main` branch and `/root` folder, then click **Save**.
6. Your site will be live at `https://YOUR_USERNAME.github.io/pdf-tool/`.

## 📄 License
This project is open-source and available under the MIT License.

---
Built with ❤️ for Privacy and Productivity.
