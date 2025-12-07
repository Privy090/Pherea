PHEREA 1.0 Frontend

A premium AI business voice agent frontend built with Next.js 14, TypeScript, TailwindCSS, Shadcn UI, and Framer Motion.

Features

🎨 Apple grade Design. Minimalist and premium interface with refined spacing and typography

🚀 Next.js 14 App Router. Modern React architecture with server components

🎭 Framer Motion. Smooth and intentional animations

🎨 TailwindCSS. Utility first CSS with a custom design system

🧩 Shadcn UI. Beautiful and accessible component library

📱 Fully Responsive. Mobile first design approach

⚡ TypeScript. Type safe development throughout

Design System

Colors. Neutral palette with gold accents (#D4A857)

Typography. Inter with system UI fallback

Spacing. 12 point grid with premium negative spacing

Border Radius. 2xl (1 rem) for all components

Shadows. Soft premium shadows (0 2px 10px rgba(0,0,0,0.06))

Transitions. Smooth 200 ms ease out transitions

Installation
npm install        # Install dependencies
npm run dev        # Run development server
npm run build      # Build for production
npm start          # Start production server

Project Structure
├── app/                     
│   ├── page.tsx             # Landing page
│   ├── onboarding/          # Onboarding flow
│   ├── dashboard/           # Main dashboard
│   ├── chat/                # Chat console
│   ├── voice/               # Voice console
│   ├── scheduling/          # Scheduling page
│   ├── knowledge/           # Knowledge base
│   └── analytics/           # Analytics dashboard
├── components/
│   ├── ui/                  # Shadcn UI components
│   ├── global/              # Global components (Nav, Sidebar, etc.)
│   ├── chat/                # Chat components
│   ├── voice/               # Voice components
│   ├── analytics/           # Analytics components
│   └── calendar/            # Calendar components
├── lib/                     # Utilities
└── public/                  # Static assets

Pages

Landing Page. Hero, features, pricing, footer

Onboarding. Multi step setup (business, website, files, voice, integrations)

Dashboard. AI status, stats, quick actions, activity feed

Chat Console. Chat list, messages, knowledge reference panel

Voice Console. Call logs, audio player, summaries

Scheduling. Calendar, meeting list, booking settings

Knowledge Base. Document viewer, categories, training

Analytics. Graphs, conversion funnel, insights

Components
Global Components

Navigation

Sidebar

TopBar

SectionHeader

EmptyState

SkeletonLoader

AnimatedLoader

Specialized Components

ChatBubble

FileDropzone

VoiceWaveform

CalendarUI

ChartWrapper

Development Stack

Next.js 14

TypeScript

TailwindCSS

Shadcn UI

Framer Motion

Lucide React

Design Principles

Minimalism

Premium spacing

Smooth animations

Consistent 12 point grid

Lucide icons

Rounded 2xl corners

Calm neutral aesthetic with gold accents

License

MIT
