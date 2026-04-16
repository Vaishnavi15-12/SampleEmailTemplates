# Pharma Email Demo

A React portfolio project demonstrating pharmaceutical email development skills including Liquid templating, conditional content blocks, and responsive table-based layouts.

## Quick Start

### Prerequisites
- Node.js v14 or higher
- npm v6 or higher

### Installation & Run

```bash
# 1. Install dependencies
npm install

# 2. Start the development server
npm start
```

The app will open at **http://localhost:3000**

---

## What This Demo Shows

| Skill | Description |
|---|---|
| **Liquid templating** | `{{ variable }}` and `{% if %}` tags for dynamic personalization |
| **Conditional blocks** | Content that shows/hides based on recipient data |
| **Table-based layout** | Outlook-safe HTML email structure |
| **Pharma compliance** | Legal footers, unsubscribe links, HCP-only disclaimers |

## Project Structure

```
pharma-email-demo/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── PharmaEmailDemo.js    ← Main component
│   │   └── PharmaEmailDemo.css   ← All styles
│   ├── App.js
│   ├── index.js
│   └── index.css
├── package.json
└── README.md
```

## Three Email Templates

1. **Doctor Outreach (HCP)** — Clinical data email to physicians with trial results table
2. **Patient Enrollment** — Welcome email for patients joining a support program
3. **Appointment Reminder** — Transactional reminder with dynamic patient name

## Build for Production

```bash
npm run build
```

Output goes to the `/build` folder, ready to deploy.
