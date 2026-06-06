# Custom New Tab Chrome Extension

A modern and customizable Chrome New Tab extension built with React, JavaScript, Tailwind CSS, and Chrome Extension Manifest V3.

## Features

### Current Features

* Custom New Tab Page
* Live Clock
* Current Date
* Google Search Bar
* Google Apps Launcher
* Website Shortcuts
* Background Image Customization
* Chrome Storage Support

### Planned Features

* Drag & Drop Widgets
* Notes Widget
* Weather Widget
* Theme Customization
* Chrome Sync Support
* Productivity Dashboard

---

## Tech Stack

### Frontend

* React
* JavaScript
* Tailwind CSS
* Vite

### Browser APIs

* Chrome Extension Manifest V1
* Chrome Storage API

---

## Project Structure

```text
src/
├── components/
├── data/
├── services/
├── hooks/
├── pages/
├── assets/
├── App.jsx
└── main.jsx
```

---

## Installation

Clone repository:

```bash
git clone https://github.com/your-username/custom-new-tab.git
```

Move into project:

```bash
cd custom-new-tab
```

Install dependencies:

```bash
npm install
```

Start development server:

```bash
npm run dev
```

---

## Build Extension

```bash
npm run build
```

Build files will be generated inside:

```text
dist/
```

---

## Load Extension

1. Open Chrome
2. Navigate to:

```text
chrome://extensions
```

3. Enable Developer Mode
4. Click Load Unpacked
5. Select the `dist` folder

---

## Development Roadmap

### Phase 1

* Clock
* Date
* Search Bar
* Google Apps Grid
* Website Shortcuts

### Phase 2

* Background Image Upload
* Settings Modal

### Phase 3

* Drag & Drop Widgets
* Notes
* Weather

### Phase 4

* Chrome Sync