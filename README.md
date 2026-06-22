# test-project

A test project built with **Node.js**, **TypeScript**, and **Next.js**.

> **Status:** Project setup in progress. Next.js and TypeScript configuration will be added as the app is scaffolded.

## About

This is a starter web application project. It uses the Next.js App Router for routing, React for the UI, and TypeScript for type-safe development.

## Tech Stack

| Layer | Technology |
|-------|------------|
| Runtime | Node.js |
| Language | TypeScript |
| Framework | Next.js (App Router) |
| UI | React |
| Package manager | npm |

## Prerequisites

- [Node.js](https://nodejs.org/) (v18 or later recommended)
- npm (included with Node.js)

## Getting Started

### 1. Clone the repository

```bash
git clone <repository-url>
cd test-project
```

### 2. Install dependencies

```bash
npm install
```

### 3. Set up environment variables

Create a `.env` file in the project root if needed:

```bash
cp .env.example .env
```

> This project includes `dotenv` for loading environment variables.

### 4. Run the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Available Scripts

| Command | Description |
|---------|-------------|
| `npm install` | Install project dependencies |
| `npm run dev` | Start the Next.js development server |
| `npm run build` | Create a production build |
| `npm run start` | Run the production server |
| `npx tsc --noEmit` | Run TypeScript type checking |

## Project Structure

```
test-project/
├── app/               # Next.js App Router (pages, layouts, API routes)
├── components/        # Reusable React components
├── lib/               # Shared utilities and helpers
├── public/            # Static assets
├── cursor.md          # Cursor AI project context
├── next.config.ts     # Next.js configuration
├── tsconfig.json      # TypeScript configuration
└── package.json
```

## Author

**mamun**

## License

ISC
