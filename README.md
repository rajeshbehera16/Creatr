# AI Creator Platform

**AI Creator Platform** is a Next.js application that helps creators generate, refine, and publish content with integrated analytics, social features, and AI-powered tooling.

## Features
- **AI blog generation**: Produce long-form drafts using Google Gemini prompts tailored to titles, categories, and tags.
- **Content improvement workflows**: Expand, simplify, or enhance existing drafts while preserving structure.
- **Creator dashboard**: Manage posts, followers, and performance metrics from a unified hub.
- **Social feed**: Explore published posts with interactive cards, liking, and commenting powered by Convex.
- **Media management**: Upload and optimize assets through ImageKit with drag-and-drop support.
- **Theme support**: Toggle light and dark modes via next-themes for consistent styling.

## Tech Stack
- **Framework**: Next.js 15 (App Router with Turbopack)
- **Language**: React 19 with server and client components
- **UI**: Tailwind CSS 4, Radix UI primitives, shadcn/ui components, lucide-react icons, sonner toasts
- **Auth**: Clerk for authentication and session management
- **Backend**: Convex serverless functions for data persistence and realtime updates
- **AI**: Google Generative AI (Gemini 1.5 Flash) for content creation and refinement
- **Utilities**: Zod validation, react-hook-form, react-quill-new editor, react-chartjs-2 analytics

## Getting Started
1. `npm install`
2. Create a `.env` file based on the required environment variables below.
3. `npm run dev`

## Available Scripts
- **npm run dev**: Start the development server with Turbopack.
- **npm run build**: Create an optimized production build.
- **npm run start**: Serve the production build.
- **npm run lint**: Run ESLint checks.

## Environment Variables
Set the following keys in `.env` (never commit secrets):
- **CONVEX_DEPLOYMENT**
- **NEXT_PUBLIC_CONVEX_URL**
- **NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY**
- **CLERK_SECRET_KEY**
- **NEXT_PUBLIC_CLERK_SIGN_IN_URL**
- **NEXT_PUBLIC_CLERK_SIGN_UP_URL**
- **CLERK_JWT_ISSUER_DOMAIN**
- **NEXT_PUBLIC_IMAGEKIT_PUBLIC_KEY**
- **NEXT_PUBLIC_IMAGEKIT_URL_ENDPOINT**
- **IMAGEKIT_PRIVATE_KEY**
- **NEXT_PUBLIC_UNSPLASH_ACCESS_KEY**
- **GEMINI_API_KEY**

## Project Structure
```text
.
├── app/
│   ├── (auth)/
│   ├── (public)/
│   ├── actions/
│   ├── api/
│   ├── dashboard/
│   ├── globals.css
│   ├── layout.js
│   └── page.js
├── components/
│   ├── ui/
│   ├── convex-client-provider.jsx
│   ├── header.jsx
│   ├── image-upload-modal.jsx
│   └── post-editor.jsx
├── convex/
│   ├── _generated/
│   ├── comments.js
│   ├── dashboard.js
│   ├── feed.js
│   ├── posts.js
│   └── schema.js
├── hooks/
│   ├── use-convex-query.js
│   └── use-store-user.jsx
├── lib/
│   ├── data.js
│   ├── imagekit.js
│   └── utils.js
├── public/
│   ├── banner.png
│   ├── logo.png
│   └── placeholder.png
├── package.json
├── next.config.mjs
└── README.md
```
