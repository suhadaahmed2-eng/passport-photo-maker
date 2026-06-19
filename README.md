# 📸 PassportPro — AI Passport Photo Generator

Built by **Salman** · Next.js + TypeScript + Tailwind CSS + Canvas API

## Features

- 🤖 **AI Background Removal** — Flood-fill + color-sampling edge detection
- 🎯 **Auto Face Crop** — Skin-tone based face detection, passport-standard centering
- 🎨 **Background Colors** — White, blue, gray, or any custom color
- 📐 **7 Size Presets** — 35×45mm, 40×50mm, 45×45mm, 2×2in, 3×4cm, 4×6cm, Custom
- ✨ **Enhancements** — Sharpen, brightness, contrast, upscale
- 🖨️ **A4 Print Sheet** — 300 DPI with cut guidelines, 4/6/8/10/12 copies
- 📥 **PNG + PDF Download** — Both formats, print-ready
- 🌙 **Dark Mode UI** — Beautiful dark design

## Quick Start

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

## Deploy to Vercel

### Option 1: Vercel CLI
```bash
npm i -g vercel
vercel
```

### Option 2: GitHub + Vercel Dashboard
1. Push this folder to a GitHub repository
2. Go to [vercel.com](https://vercel.com) → New Project
3. Import your GitHub repo
4. Click **Deploy** — zero configuration needed!

### Option 3: One-click
[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new)

## Project Structure

```
src/
├── app/
│   ├── layout.tsx          # Root layout with metadata
│   ├── page.tsx            # Main app with workflow
│   └── globals.css         # Design system & utilities
├── components/
│   ├── UploadZone.tsx      # Drag-and-drop upload
│   ├── PhotoPreview.tsx    # Before/After/Split preview
│   ├── BackgroundSelector.tsx  # Color presets + picker
│   ├── SizeSelector.tsx    # Passport size presets
│   ├── EnhancementControls.tsx # Sharpen/brightness/contrast
│   ├── PrintSheet.tsx      # A4 sheet generator & download
│   ├── ProcessingStatus.tsx    # Animated step indicator
│   └── Footer.tsx          # "Built by Salman" footer
├── lib/
│   └── imageProcessing.ts  # Core Canvas API processing
└── types/
    └── index.ts            # TypeScript types
```

## How It Works

All processing happens **100% client-side** — no server, no API keys, no data uploaded anywhere.

1. **Background Removal**: Edge-flood-fill algorithm samples background color from corners and removes similar pixels with feathered edges
2. **Face Detection**: Skin-tone pixel analysis to locate the face region
3. **Passport Crop**: Centers the face at passport-standard proportions (face = 70-80% of photo height)
4. **Enhancement**: Canvas filter API for brightness/contrast, custom convolution kernel for sharpening
5. **A4 Sheet**: Calculates real mm→px dimensions at 300 DPI, places photos with cut marks

## Tech Stack

- **Next.js 14** — App Router
- **TypeScript** — Full type safety
- **Tailwind CSS** — Utility-first styling
- **Canvas API** — All image processing
- **react-dropzone** — File upload
- **react-colorful** — Color picker
- **jsPDF** — PDF generation

---

Built with ❤️ by **Salman**
