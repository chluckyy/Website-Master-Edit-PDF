# Master Edit PDF — All-in-One Full-Stack PDF Workspace

Master Edit PDF is a modern, high-performance, and feature-rich web application designed for complete PDF document management and editing.

The platform provides powerful tools including PDF merge, compression, split, page deletion, rotation, a full-featured visual canvas editor, and dynamic AI-powered OCR (Optical Character Recognition).

---

# Features

## 1. Visual PDF Editor (Canvas Editor)

- Add text, freehand drawings with a smooth pencil tool, geometric shapes such as rectangles, circles, triangles, and lines directly on top of PDF pages.
- Supports image insertion, color customization, color picker tools, and adjustable stroke thickness.
- Includes per-page Undo & Redo history for a more flexible and secure editing workflow.

---

## 2. AI-Powered OCR (Optical Character Recognition)

- Powered by Tesseract.js to recognize and extract text from scanned PDF documents directly in the browser without requiring additional software installation.
- Supports Invisible Text Layer technology, allowing scanned-image PDFs to have selectable, searchable, and copyable text while preserving the original document appearance.

---

## 3. Responsive Side Tools Panel

- Flexible and responsive tools panel optimized for multiple screen sizes and devices.
- Collapsible and expandable sidebar with smooth transitions to maximize PDF preview workspace during editing sessions.

---

## 4. All-in-One PDF Tools

- Rotate: Quickly rotate PDF pages.
- Merge: Combine multiple PDF files into a single document.
- Compress: Reduce PDF file size with Extreme, Recommended, and High Quality compression modes.
- Delete: Instantly remove selected pages.
- Split: Separate large PDF documents into smaller individual files.

---

# Installation & Local Development Guide

Follow the steps below to run Master Edit PDF locally on your machine.

---

## 1. System Requirements

Make sure the following tools are installed:

- Node.js (Recommended: v18.x or v20.x LTS and above)
- npm (included with Node.js)
- Modern web browser such as Google Chrome, Mozilla Firefox, Safari, or Microsoft Edge

---

## 2. Clone or Download the Repository

Clone the repository using Git:

```bash
git clone <your-github-repository-url>
cd react-example
```

Alternatively, you may download the `.zip` archive, extract it locally, and open the extracted folder in your terminal.

---

## 3. Install Dependencies

Inside the project root directory, run:

```bash
npm install
```

This command installs all frontend and backend dependencies defined in `package.json`, including React, Vite, Tailwind CSS, pdf-lib, Tesseract.js, and other required modules.

---

## 4. Run Development Server

Start the local development server with hot reload support:

```bash
npm run dev
```

Once the server is running, open your browser and visit:

```text
http://localhost:3000
```

You can now test all PDF editing, OCR, rotation, merge, split, and compression features locally.

---

## 5. Production Build & Start

To generate an optimized production build:

```bash
npm run build
```

After the build process is complete, start the production server:

```bash
npm run start
```

The production version will run on port `3000` with improved performance and optimized asset delivery.

---

# Project Structure

```text
├── src/
│   ├── components/
│   │   ├── PdfWorkspace.tsx     # Main PDF canvas workspace and Fabric.js editor logic
│   │   └── ErrorBoundary.tsx    # UI crash protection component
│   ├── App.tsx                  # Landing page and operation mode selector
│   ├── index.css                # Tailwind CSS v4 configuration and custom styling
│   ├── main.tsx                 # React frontend entry point
│   └── types.ts                 # Global TypeScript interfaces and type definitions
├── server.ts                    # Express.js backend server with Vite middleware integration
├── package.json                 # Project scripts and dependency configuration
└── README.md                    # Full project documentation
```