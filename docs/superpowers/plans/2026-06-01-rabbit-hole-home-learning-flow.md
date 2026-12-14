# Rabbit Hole Home Screen and Learning Flow — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the Home Screen and Learning Flow for the Rabbit Hole mobile-first web application with premium Arc Browser/Linear-inspired design.

**Architecture:** Next.js 14 App Router with custom components built on heavily customized shadcn/ui primitives. Mock data drives all screens. Horizontal CSS scroll-snap for carousels, Framer Motion for card transitions, mobile-first responsive.

**Tech Stack:** Next.js 14, TypeScript, Tailwind CSS, shadcn/ui, Framer Motion

---

## File Map

```
rabbit-hole/
├── app/
│   ├── globals.css                          # Global styles + design system CSS variables
│   ├── layout.tsx                           # Root layout with fonts + providers
│   ├── page.tsx                             # Home screen page
│   ├── learn/
│   │   └── [topicId]/
│   │       ├── page.tsx                     # Topic detail screen
│   │       └── cards/
│   │           └── page.tsx                 # Learning flow (swipeable cards + audio)
│   └── fonts/                              # Local font files or imports
├── components/
│   ├── ui/
│   │   ├── button.tsx                       # shadcn/ui button — customized
│   │   ├── avatar.tsx                       # shadcn/ui avatar — customized
│   │   └── progress.tsx                     # Progress bar component
│   ├── home/
│   │   ├── header.tsx                       # Greeting + avatar
│   │   ├── search-bar.tsx                   # Large premium search input
│   │   ├── section.tsx                      # Section title + horizontal scroll
│   │   └── topic-card.tsx                   # Reusable premium topic card
│   ├── topic-detail/
│   │   ├── hero-section.tsx                 # Hero image + title
│   │   ├── topic-meta.tsx                   # Duration, cards, creator info
│   │   └── action-bar.tsx                   # Save + Start CTA buttons
│   └── learning/
│       ├── card-deck.tsx                    # Swipeable card container
│       ├── card-content.tsx                 # Individual card body
│       ├── card-header.tsx                  # Progress bar + counter
│       ├── card-footer.tsx                  # Audio controls + Save/Share
│       └── audio-player.tsx                 # Play/pause with progress
├── lib/
│   ├── types.ts                             # TypeScript type definitions
│   └── mock-data.ts                         # Mock data for topics, cards, user
├── tailwind.config.ts                       # Custom design tokens
└── next.config.ts
```

---

### Task 1: Project Scaffolding and Design System Setup

**Files:**
- Create: `rabbit-hole/` (initialize Next.js)
- Create: `tailwind.config.ts`
- Create: `app/globals.css`
- Create: `app/layout.tsx`

- [ ] **Step 1: Initialize Next.js 14 with TypeScript**

```bash
npx create-next-app@latest rabbit-hole --typescript --tailwind --eslint --app --src-dir=false --import-alias="@/*"
cd rabbit-hole
```

- [ ] **Step 2: Install shadcn/ui and required dependencies**

```bash
npx shadcn@latest init -d
npx shadcn@latest add button avatar card progress
npm install framer-motion
```

- [ ] **Step 3: Configure Tailwind with custom design tokens**

Edit `tailwind.config.ts` — replace content with:

```ts
import type { Config } from "tailwindcss";
import animate from "tailwindcss-animate";

const config: Config = {
  content: [
    "./pages/**/*.{js,ts,jsx,tsx,mdx}",
    "./components/**/*.{js,ts,jsx,tsx,mdx}",
    "./app/**/*.{js,ts,jsx,tsx,mdx}",
  ],
  theme: {
    extend: {
      fontFamily: {
        sans: ["var(--font-geist-sans)", "system-ui", "sans-serif"],
        serif: ["var(--font-merriweather)", "Georgia", "serif"],
      },
      borderRadius: {
        xl: "16px",
        "2xl": "20px",
        "3xl": "24px",
        "4xl": "32px",
      },
      colors: {
        rabbit: {
          50: "#f8f8f8",
          100: "#f0f0f0",
          200: "#e4e4e4",
          300: "#d1d1d1",
          400: "#a3a3a3",
          500: "#737373",
          600: "#525252",
          700: "#404040",
          800: "#262626",
          900: "#1a1a1a",
          950: "#0d0d0d",
        },
        accent: {
          DEFAULT: "#1a1a1a",
          foreground: "#ffffff",
        },
      },
      boxShadow: {
        card: "0 2px 8px rgba(0,0,0,0.04), 0 1px 2px rgba(0,0,0,0.02)",
        elevate: "0 8px 30px rgba(0,0,0,0.06), 0 2px 8px rgba(0,0,0,0.04)",
        soft: "0 1px 3px rgba(0,0,0,0.03)",
      },
      letterSpacing: {
        tight: "-0.02em",
        normal: "0em",
        wide: "0.02em",
      },
    },
  },
  plugins: [animate],
};
export default config;
```

- [ ] **Step 4: Write global CSS with design system variables**

Edit `app/globals.css`:

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  :root {
    --background: #ffffff;
    --foreground: #1a1a1a;
    --muted: #737373;
    --border: #e4e4e4;
    --card: #ffffff;
    --radius: 24px;
  }
}

@layer base {
  * {
    @apply border-[var(--border)];
  }
  body {
    @apply bg-white text-[var(--foreground)] font-sans antialiased;
  }
}

@layer utilities {
  .scrollbar-hide {
    -ms-overflow-style: none;
    scrollbar-width: none;
  }
  .scrollbar-hide::-webkit-scrollbar {
    display: none;
  }
  .reading-width {
    max-width: 480px;
    margin-left: auto;
    margin-right: auto;
  }
}

/* Smooth scrolling */
html {
  scroll-behavior: smooth;
}

/* Prevent text size adjustment on orientation change */
html {
  -webkit-text-size-adjust: 100%;
}

/* Custom selection */
::selection {
  background-color: #1a1a1a;
  color: #ffffff;
}
```

- [ ] **Step 5: Set up root layout with fonts**

Edit `app/layout.tsx`:

```tsx
import type { Metadata } from "next";
import localFont from "next/font/local";
import "./globals.css";

const geistSans = localFont({
  src: "./fonts/GeistVF.woff",
  variable: "--font-geist-sans",
  weight: "100 900",
});

const geistMono = localFont({
  src: "./fonts/GeistMonoVF.woff",
  variable: "--font-geist-mono",
  weight: "100 900",
});

export const metadata: Metadata = {
  title: "Rabbit Hole",
  description: "Fall into a rabbit hole of curiosity-driven learning",
  viewport: "width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no",
};

export default function RootLayout({
  children,
}: Readonly<{ children: React.ReactNode }>) {
  return (
    <html lang="en">
      <body className={`${geistSans.variable} ${geistMono.variable} font-sans`}>
        <main className="min-h-screen max-w-[600px] mx-auto px-5 py-6">
          {children}
        </main>
      </body>
    </html>
  );
}
```

Note: You need to first download the Geist font files or replace with Google Fonts import. Run:

```bash
curl -o "app/fonts/GeistVF.woff" "https://raw.githubusercontent.com/vercel/geist-font/main/fonts/geist-sans/Geist-Regular.woff2"
```

Or use `next/font/google` instead:

```tsx
import { Inter, Merriweather } from "next/font/google";

const inter = Inter({
  subsets: ["latin"],
  variable: "--font-geist-sans",
});

const merriweather = Merriweather({
  subsets: ["latin"],
  weight: ["300", "400", "700", "900"],
  variable: "--font-merriweather",
});
```

Use the Google Fonts approach if Geist isn't available.

---

### Task 2: Type Definitions and Mock Data

**Files:**
- Create: `lib/types.ts`
- Create: `lib/mock-data.ts`

- [ ] **Step 1: Create TypeScript type definitions**

Write `lib/types.ts`:

```ts
export interface Creator {
  id: string;
  name: string;
  avatar: string;
}

export interface Topic {
  id: string;
  title: string;
  description: string;
  image: string;
  duration: string;
  cardCount: number;
  completionCount: string;
  progress?: number;
  timeRemaining?: string;
  creator: Creator;
  saved?: boolean;
}

export interface CardContent {
  id: string;
  type: "hook" | "fact" | "timeline" | "diagram" | "comparison" | "prediction" | "poll" | "question";
  title: string;
  body: string;
  image?: string;
  options?: string[];
  fact?: string;
  comparisonA?: string;
  comparisonB?: string;
}

export interface QuizQuestion {
  id: string;
  question: string;
  options: string[];
  correctIndex: number;
}

export interface CompletedTopic extends Topic {
  score: number;
  totalQuestions: number;
  xpEarned: number;
}
```

- [ ] **Step 2: Create mock data**

Write `lib/mock-data.ts`:

```ts
import { Topic, CardContent, QuizQuestion } from "./types";

export const user = {
  name: "Alex",
  avatar: "",
  initials: "A",
};

export const topics: Topic[] = [
  {
    id: "concorde",
    title: "Why Concorde Failed",
    description: "A story about engineering brilliance, economics, and timing.",
    image: "https://images.unsplash.com/photo-1542296332-2e4473faf563?w=600&q=80",
    duration: "5 min",
    cardCount: 12,
    completionCount: "1.2K",
    progress: 0,
    creator: { id: "c1", name: "Sarah Chen", avatar: "" },
  },
  {
    id: "fermi-paradox",
    title: "The Fermi Paradox",
    description: "Where is everybody? A journey through the great silence.",
    image: "https://images.unsplash.com/photo-1462331940025-496dfbfc7564?w=600&q=80",
    duration: "8 min",
    cardCount: 15,
    completionCount: "3.4K",
    progress: 33,
    timeRemaining: "5 min left",
    creator: { id: "c2", name: "Marcus Webb", avatar: "" },
  },
  {
    id: "gps",
    title: "How GPS Works",
    description: "The invisible grid that guides the world.",
    image: "https://images.unsplash.com/photo-1446776811953-b23d57bd21aa?w=600&q=80",
    duration: "6 min",
    cardCount: 10,
    completionCount: "2.1K",
    creator: { id: "c3", name: "Emily Torres", avatar: "" },
  },
  {
    id: "butterfly-effect",
    title: "The Butterfly Effect",
    description: "How small changes create enormous consequences.",
    image: "https://images.unsplash.com/photo-1550684376-efcbd6e3f031?w=600&q=80",
    duration: "4 min",
    cardCount: 8,
    completionCount: "890",
    creator: { id: "c4", name: "David Kim", avatar: "" },
  },
  {
    id: "ocean-trenches",
    title: "Deep Sea Trenches",
    description: "Exploring the deepest places on Earth.",
    image: "https://images.unsplash.com/photo-1559128010-7c1ad6e1b6a5?w=600&q=80",
    duration: "7 min",
    cardCount: 14,
    completionCount: "560",
    creator: { id: "c5", name: "Lisa Park", avatar: "" },
  },
];

export const continuedTopics: Topic[] = [
  topics[1], // Fermi Paradox in progress
];

export const trendingTopics: Topic[] = [
  topics[0], // Concorde
  topics[2], // GPS
  topics[3], // Butterfly Effect
  topics[4], // Deep Sea Trenches
  topics[1], // Fermi Paradox
];

export const communityTopics: Topic[] = [
  { ...topics[3], creator: { id: "c6", name: "Jordan Lee", avatar: "" } },
  { ...topics[4], creator: { id: "c7", name: "Priya Sharma", avatar: "" } },
  { ...topics[2], creator: { id: "c8", name: "Tom Baker", avatar: "" } },
  { ...topics[0], creator: { id: "c9", name: "Anna Wolf", avatar: "" } },
];

export const learningCards: CardContent[] = [
  {
    id: "hook-1",
    type: "hook",
    title: "The Fastest Passenger Plane Ever Built",
    body: "For nearly three decades, Concorde crossed the Atlantic in under 3.5 hours — less than half the time of a conventional flight. It was one of the most ambitious engineering projects in aviation history, pushing the boundaries of speed, altitude, and design.",
    image: "https://images.unsplash.com/photo-1542296332-2e4473faf563?w=800&q=80",
  },
  {
    id: "fact-1",
    type: "fact",
    title: "Supersonic by Design",
    body: "Concorde cruised at Mach 2.04 — more than twice the speed of sound. At 60,000 feet, passengers could see the curvature of the Earth. The cabin was only 8.5 feet wide, barely enough for four seats across, but the experience was unparalleled.",
    fact: "The heat from air friction expanded the airframe by up to 10 inches during flight.",
    image: "https://images.unsplash.com/photo-1464037866556-6812c9d1c72e?w=800&q=80",
  },
  {
    id: "timeline-1",
    type: "timeline",
    title: "The Race to Supersonic",
    body: "The 1960s saw a fierce competition between British/French and Soviet engineers to be the first with a supersonic passenger jet. The Tu-144 flew first, but Concorde was the one that prevailed.",
    fact: "First flight: 1969 | First commercial flight: 1976 | Retired: 2003",
    image: "https://images.unsplash.com/photo-1436491865332-7a61a109cc05?w=800&q=80",
  },
  {
    id: "diagram-1",
    type: "diagram",
    title: "How a Delta Wing Works",
    body: "Concorde used an ogival delta wing, a shape designed to perform well at both subsonic and supersonic speeds. This distinctive shape gave Concorde its iconic silhouette and enabled stable flight across a wide speed range.",
    image: "https://images.unsplash.com/photo-1529074963767-98f45c47344e?w=800&q=80",
  },
  {
    id: "comparison-1",
    type: "comparison",
    title: "Concorde vs. Modern Aircraft",
    body: "Concorde prioritized speed above all else. Modern aircraft prioritize efficiency. The contrast reveals how much the aviation industry has changed.",
    comparisonA: "Concorde: 100 passengers, Mach 2.04, $20M per plane (1960s)",
    comparisonB: "A380: 850 passengers, Mach 0.85, $445M per plane (2000s)",
    image: "https://images.unsplash.com/photo-1556388158-158f3c440a63?w=800&q=80",
  },
  {
    id: "prediction-1",
    type: "prediction",
    title: "The Future of Supersonic Travel",
    body: "NASA's X-59 and Boom Supersonic are working on a new generation of supersonic aircraft. Will we ever fly supersonic again? What would it take to make it economically viable?",
    options: ["Within 10 years", "Within 25 years", "Not in our lifetime", "Never again"],
    image: "https://images.unsplash.com/photo-1446776811953-b23d57bd21aa?w=800&q=80",
  },
  {
    id: "poll-1",
    type: "poll",
    title: "What Matters Most in Air Travel?",
    body: "If you could only choose one, which would you prioritize for the future of flight?",
    options: ["Speed", "Cost", "Environment", "Comfort"],
    image: "https://images.unsplash.com/photo-1436491865332-7a61a109cc05?w=800&q=80",
  },
  {
    id: "question-1",
    type: "question",
    title: "Quick Quiz",
    body: "What was the primary reason Concorde was retired?",
    options: [
      "Fuel costs after 9/11",
      "Lack of passenger demand",
      "Economics and operating costs",
      "Safety regulations",
    ],
    image: "https://images.unsplash.com/photo-1464037866556-6812c9d1c72e?w=800&q=80",
  },
];

export const quizQuestions: QuizQuestion[] = [
  {
    id: "q1",
    question: "Why did Concorde ultimately fail?",
    options: ["Fuel costs", "Lack of demand", "Economics and operating costs", "Safety regulations"],
    correctIndex: 2,
  },
  {
    id: "q2",
    question: "What speed did Concorde cruise at?",
    options: ["Mach 1.5", "Mach 2.04", "Mach 3.0", "Mach 1.0"],
    correctIndex: 1,
  },
  {
    id: "q3",
    question: "In what year did Concorde first fly commercially?",
    options: ["1969", "1976", "1985", "1990"],
    correctIndex: 1,
  },
  {
    id: "q4",
    question: "What shaped wing did Concorde use?",
    options: ["Swept wing", "Delta wing", "Ogival delta wing", "Straight wing"],
    correctIndex: 2,
  },
  {
    id: "q5",
    question: "How many passengers could Concorde carry?",
    options: ["50", "100", "200", "350"],
    correctIndex: 1,
  },
];

export const connectedTopics = [
  {
    id: "supersonic-flight",
    title: "Supersonic Flight",
    color: "#f0f0f0",
  },
  {
    id: "jet-engines",
    title: "Jet Engines",
    color: "#e8e8e8",
  },
  {
    id: "airline-economics",
    title: "Airline Economics",
    color: "#e0e0e0",
  },
  {
    id: "boeing-vs-airbus",
    title: "Boeing vs Airbus",
    color: "#f5f5f5",
  },
  {
    id: "nasa-x59",
    title: "NASA X-59",
    color: "#ebebeb",
  },
];
```

---

### Task 3: Avatar and Button Components

**Files:**
- Modify: `components/ui/avatar.tsx`
- Modify: `components/ui/button.tsx`

- [ ] **Step 1: Override shadcn/ui avatar for premium look**

Edit `components/ui/avatar.tsx` — replace with:

```tsx
"use client"

import * as React from "react"
import * as AvatarPrimitive from "@radix-ui/react-avatar"
import { cn } from "@/lib/utils"

const Avatar = React.forwardRef<
  React.ElementRef<typeof AvatarPrimitive.Root>,
  React.ComponentPropsWithoutRef<typeof AvatarPrimitive.Root> & { size?: "sm" | "md" | "lg" }
>(({ className, size = "md", ...props }, ref) => (
  <AvatarPrimitive.Root
    ref={ref}
    className={cn(
      "relative flex shrink-0 overflow-hidden rounded-full",
      size === "sm" && "h-8 w-8",
      size === "md" && "h-10 w-10",
      size === "lg" && "h-14 w-14",
      className
    )}
    {...props}
  />
))
Avatar.displayName = AvatarPrimitive.Root.displayName

const AvatarImage = React.forwardRef<
  React.ElementRef<typeof AvatarPrimitive.Image>,
  React.ComponentPropsWithoutRef<typeof AvatarPrimitive.Image>
>(({ className, ...props }, ref) => (
  <AvatarPrimitive.Image
    ref={ref}
    className={cn("aspect-square h-full w-full", className)}
    {...props}
  />
))
AvatarImage.displayName = AvatarPrimitive.Image.displayName

const AvatarFallback = React.forwardRef<
  React.ElementRef<typeof AvatarPrimitive.Fallback>,
  React.ComponentPropsWithoutRef<typeof AvatarPrimitive.Fallback>
>(({ className, ...props }, ref) => (
  <AvatarPrimitive.Fallback
    ref={ref}
    className={cn(
      "flex h-full w-full items-center justify-center rounded-full bg-[#f0f0f0] text-[#525252] font-medium",
      className
    )}
    {...props}
  />
))
AvatarFallback.displayName = AvatarPrimitive.Fallback.displayName

export { Avatar, AvatarImage, AvatarFallback }
```

- [ ] **Step 2: Override shadcn/ui button for premium styling**

Edit `components/ui/button.tsx` — replace with:

```tsx
import * as React from "react"
import { Slot } from "@radix-ui/react-slot"
import { cva, type VariantProps } from "class-variance-authority"
import { cn } from "@/lib/utils"

const buttonVariants = cva(
  "inline-flex items-center justify-center whitespace-nowrap rounded-[24px] text-sm font-medium transition-all duration-200 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[#1a1a1a] focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50",
  {
    variants: {
      variant: {
        default: "bg-[#1a1a1a] text-white hover:bg-[#333] active:scale-[0.97]",
        outline: "border border-[#e4e4e4] bg-white text-[#404040] hover:bg-[#f8f8f8] active:scale-[0.97]",
        ghost: "text-[#525252] hover:bg-[#f5f5f5] hover:text-[#1a1a1a]",
        link: "text-[#1a1a1a] underline-offset-4 hover:underline",
      },
      size: {
        default: "h-11 px-6 py-3",
        sm: "h-9 rounded-[20px] px-4 text-xs",
        lg: "h-14 rounded-[28px] px-8 text-base",
        icon: "h-11 w-11 rounded-full",
      },
    },
    defaultVariants: {
      variant: "default",
      size: "default",
    },
  }
)

export interface ButtonProps
  extends React.ButtonHTMLAttributes<HTMLButtonElement>,
    VariantProps<typeof buttonVariants> {
  asChild?: boolean
}

const Button = React.forwardRef<HTMLButtonElement, ButtonProps>(
  ({ className, variant, size, asChild = false, ...props }, ref) => {
    const Comp = asChild ? Slot : "button"
    return (
      <Comp
        className={cn(buttonVariants({ variant, size, className }))}
        ref={ref}
        {...props}
      />
    )
  }
)
Button.displayName = "Button"

export { Button, buttonVariants }
```

---

### Task 4: Home Screen — Header and Search

**Files:**
- Create: `components/home/header.tsx`
- Create: `components/home/search-bar.tsx`

- [ ] **Step 1: Create header component**

Write `components/home/header.tsx`:

```tsx
"use client"

import { Avatar, AvatarFallback } from "@/components/ui/avatar"
import { user } from "@/lib/mock-data"

export function HomeHeader() {
  return (
    <header className="flex items-center justify-between mb-8">
      <div>
        <p className="text-sm text-[#a3a3a3] font-medium tracking-wide uppercase">
          Welcome back
        </p>
        <h1 className="text-2xl font-semibold text-[#1a1a1a] mt-0.5">
          Hello, {user.name}
        </h1>
      </div>
      <Avatar className="ring-2 ring-[#f0f0f0] ring-offset-2">
        <AvatarFallback className="text-sm">{user.initials}</AvatarFallback>
      </Avatar>
    </header>
  )
}
```

- [ ] **Step 2: Create search bar component**

Write `components/home/search-bar.tsx`:

```tsx
"use client"

import { Search } from "lucide-react"

const examples = [
  { label: "Why Concorde Failed", query: "concorde" },
  { label: "The Fermi Paradox", query: "fermi-paradox" },
  { label: "How GPS Works", query: "gps" },
]

export function SearchBar() {
  return (
    <div className="mb-10">
      <div className="relative">
        <div className="absolute left-5 top-1/2 -translate-y-1/2 text-[#a3a3a3] pointer-events-none">
          <Search className="h-5 w-5" />
        </div>
        <input
          type="text"
          placeholder="What do you want to learn today?"
          className="w-full h-14 pl-14 pr-6 bg-[#f8f8f8] border border-[#e4e4e4] rounded-[24px] text-base text-[#1a1a1a] placeholder:text-[#a3a3a3] focus:outline-none focus:border-[#1a1a1a] focus:bg-white transition-all duration-300"
        />
      </div>
      <div className="flex gap-2 mt-3 px-1 flex-wrap">
        {examples.map((ex) => (
          <button
            key={ex.query}
            className="text-sm text-[#a3a3a3] hover:text-[#1a1a1a] transition-colors duration-200 px-3 py-1 rounded-full hover:bg-[#f5f5f5]"
          >
            {ex.label}
          </button>
        ))}
      </div>
    </div>
  )
}
```

---

### Task 5: Home Screen — Topic Card and Sections

**Files:**
- Create: `components/home/topic-card.tsx`
- Create: `components/home/section.tsx`

- [ ] **Step 1: Create premium topic card component**

Write `components/home/topic-card.tsx`:

```tsx
"use client"

import { motion } from "framer-motion"
import { Topic } from "@/lib/types"
import { Avatar, AvatarFallback } from "@/components/ui/avatar"

interface TopicCardProps {
  topic: Topic
  variant?: "default" | "continue"
}

export function TopicCard({ topic, variant = "default" }: TopicCardProps) {
  return (
    <motion.article
      whileTap={{ scale: 0.97 }}
      className="flex-shrink-0 w-[200px] sm:w-[220px] bg-white rounded-[24px] overflow-hidden shadow-card border border-[#f0f0f0] cursor-pointer hover:shadow-elevate transition-shadow duration-300"
    >
      {/* Image */}
      <div className="relative h-[130px] sm:h-[140px] overflow-hidden">
        <div
          className="w-full h-full bg-cover bg-center"
          style={{ backgroundImage: `url(${topic.image})` }}
        />
        {topic.progress !== undefined && variant === "continue" && (
          <div className="absolute bottom-2 left-3 right-3">
            <div className="h-1 bg-white/30 rounded-full overflow-hidden">
              <div
                className="h-full bg-white rounded-full transition-all"
                style={{ width: `${topic.progress}%` }}
              />
            </div>
          </div>
        )}
      </div>

      {/* Content */}
      <div className="p-4">
        <h3 className="font-sans text-sm font-semibold text-[#1a1a1a] leading-tight line-clamp-1">
          {topic.title}
        </h3>

        <div className="flex items-center gap-2 mt-2 text-xs text-[#a3a3a3]">
          <span>{topic.duration}</span>
          <span className="w-1 h-1 rounded-full bg-[#d1d1d1]" />
          <span>{topic.completionCount} completed</span>
        </div>

        {variant === "continue" && topic.timeRemaining && (
          <p className="text-xs text-[#525252] mt-2 font-medium">
            {topic.timeRemaining}
          </p>
        )}

        {variant === "default" && (
          <div className="flex items-center gap-2 mt-3 pt-3 border-t border-[#f0f0f0]">
            <Avatar className="h-5 w-5">
              <AvatarFallback className="text-[8px]">
                {topic.creator.name.split(" ").map(n => n[0]).join("")}
              </AvatarFallback>
            </Avatar>
            <span className="text-xs text-[#a3a3a3]">{topic.creator.name}</span>
          </div>
        )}
      </div>
    </motion.article>
  )
}
```

- [ ] **Step 2: Create section wrapper with horizontal scroll**

Write `components/home/section.tsx`:

```tsx
"use client"

import { ReactNode } from "react"

interface SectionProps {
  title: string
  children: ReactNode
}

export function Section({ title, children }: SectionProps) {
  return (
    <section className="mb-10">
      <h2 className="text-base font-semibold text-[#1a1a1a] mb-4 px-0.5">
        {title}
      </h2>
      <div className="overflow-x-auto scrollbar-hide -mx-5 px-5">
        <div className="flex gap-4 pb-2">
          {children}
        </div>
      </div>
    </section>
  )
}
```

---

### Task 6: Home Screen Page Integration

**Files:**
- Modify: `app/page.tsx`

- [ ] **Step 1: Build the home page with all sections**

Edit `app/page.tsx`:

```tsx
import { HomeHeader } from "@/components/home/header"
import { SearchBar } from "@/components/home/search-bar"
import { Section } from "@/components/home/section"
import { TopicCard } from "@/components/home/topic-card"
import { continuedTopics, trendingTopics, communityTopics } from "@/lib/mock-data"

export default function HomePage() {
  return (
    <div>
      <HomeHeader />
      <SearchBar />

      <Section title="Continue Learning">
        {continuedTopics.map((topic) => (
          <TopicCard key={topic.id} topic={topic} variant="continue" />
        ))}
      </Section>

      <Section title="Trending Rabbit Holes">
        {trendingTopics.map((topic) => (
          <TopicCard key={topic.id} topic={topic} />
        ))}
      </Section>

      <Section title="Created by the Community">
        {communityTopics.map((topic) => (
          <TopicCard key={topic.id} topic={topic} />
        ))}
      </Section>
    </div>
  )
}
```

- [ ] **Step 2: Verify build**

```bash
cd rabbit-hole; npx next build
```

Expected: Build succeeds, home page renders with all three sections.

---

### Task 7: Topic Detail Screen

**Files:**
- Create: `app/learn/[topicId]/page.tsx`
- Create: `components/topic-detail/hero-section.tsx`
- Create: `components/topic-detail/topic-meta.tsx`
- Create: `components/topic-detail/action-bar.tsx`

- [ ] **Step 1: Create hero section**

Write `components/topic-detail/hero-section.tsx`:

```tsx
"use client"

import { Topic } from "@/lib/types"

interface HeroSectionProps {
  topic: Topic
}

export function HeroSection({ topic }: HeroSectionProps) {
  return (
    <div className="mb-8">
      {/* Hero Image */}
      <div
        className="w-full h-[240px] sm:h-[300px] rounded-[24px] bg-cover bg-center mb-6"
        style={{ backgroundImage: `url(${topic.image})` }}
      />
      {/* Title & Description */}
      <div className="reading-width">
        <h1 className="font-serif text-3xl sm:text-4xl font-bold text-[#1a1a1a] leading-tight mb-3">
          {topic.title}
        </h1>
        <p className="text-base text-[#737373] leading-relaxed">
          {topic.description}
        </p>
      </div>
    </div>
  )
}
```

- [ ] **Step 2: Create topic metadata component**

Write `components/topic-detail/topic-meta.tsx`:

```tsx
"use client"

import { Topic } from "@/lib/types"
import { Avatar, AvatarFallback } from "@/components/ui/avatar"
import { Clock, Layers } from "lucide-react"

interface TopicMetaProps {
  topic: Topic
}

export function TopicMeta({ topic }: TopicMetaProps) {
  return (
    <div className="reading-width mb-8">
      {/* Stats */}
      <div className="flex items-center gap-4 text-sm text-[#737373] mb-5">
        <div className="flex items-center gap-1.5">
          <Clock className="h-4 w-4" />
          <span>{topic.duration}</span>
        </div>
        <span className="w-1 h-1 rounded-full bg-[#d1d1d1]" />
        <div className="flex items-center gap-1.5">
          <Layers className="h-4 w-4" />
          <span>{topic.cardCount} cards</span>
        </div>
      </div>
      {/* Creator */}
      <div className="flex items-center gap-3">
        <Avatar className="h-9 w-9">
          <AvatarFallback className="text-xs">
            {topic.creator.name.split(" ").map(n => n[0]).join("")}
          </AvatarFallback>
        </Avatar>
        <div>
          <p className="text-sm font-medium text-[#1a1a1a]">{topic.creator.name}</p>
          <p className="text-xs text-[#a3a3a3]">Creator</p>
        </div>
      </div>
    </div>
  )
}
```

- [ ] **Step 3: Create action bar**

Write `components/topic-detail/action-bar.tsx`:

```tsx
"use client"

import { Button } from "@/components/ui/button"
import { Bookmark, Play } from "lucide-react"

export function ActionBar() {
  return (
    <div className="reading-width flex items-center gap-3 mb-8">
      <Button variant="outline" size="lg" className="flex-1 gap-2">
        <Bookmark className="h-4 w-4" />
        Save
      </Button>
      <Button size="lg" className="flex-1 gap-2">
        <Play className="h-4 w-4 fill-current" />
        Start Learning
      </Button>
    </div>
  )
}
```

- [ ] **Step 4: Create topic detail page**

Write `app/learn/[topicId]/page.tsx`:

```tsx
"use client"

import { useParams } from "next/navigation"
import { topics } from "@/lib/mock-data"
import { HeroSection } from "@/components/topic-detail/hero-section"
import { TopicMeta } from "@/components/topic-detail/topic-meta"
import { ActionBar } from "@/components/topic-detail/action-bar"
import Link from "next/link"
import { ArrowLeft } from "lucide-react"

export default function TopicDetailPage() {
  const params = useParams()
  const topic = topics.find((t) => t.id === params.topicId)

  if (!topic) {
    return (
      <div className="flex items-center justify-center min-h-[60vh]">
        <p className="text-[#a3a3a3]">Topic not found</p>
      </div>
    )
  }

  return (
    <div>
      <Link
        href="/"
        className="inline-flex items-center gap-1 text-sm text-[#a3a3a3] hover:text-[#1a1a1a] transition-colors mb-6"
      >
        <ArrowLeft className="h-4 w-4" />
        Back
      </Link>

      <HeroSection topic={topic} />
      <TopicMeta topic={topic} />
      <ActionBar />
    </div>
  )
}
```

---

### Task 8: Learning Experience — Card Components

**Files:**
- Create: `components/learning/card-header.tsx`
- Create: `components/learning/card-content.tsx`
- Create: `components/learning/card-footer.tsx`
- Create: `components/learning/card-deck.tsx`
- Create: `app/learn/[topicId]/cards/page.tsx`

- [ ] **Step 1: Create card header with progress bar and counter**

Write `components/learning/card-header.tsx`:

```tsx
"use client"

interface CardHeaderProps {
  current: number
  total: number
}

export function CardHeader({ current, total }: CardHeaderProps) {
  const progress = ((current + 1) / total) * 100

  return (
    <div className="mb-6">
      {/* Progress bar */}
      <div className="h-1 bg-[#f0f0f0] rounded-full overflow-hidden mb-3">
        <div
          className="h-full bg-[#1a1a1a] rounded-full transition-all duration-500 ease-out"
          style={{ width: `${progress}%` }}
        />
      </div>
      {/* Counter */}
      <p className="text-sm text-[#a3a3a3] font-medium text-center">
        {current + 1} of {total}
      </p>
    </div>
  )
}
```

- [ ] **Step 2: Create card content with variants**

Write `components/learning/card-content.tsx`:

```tsx
"use client"

import { CardContent as CardData } from "@/lib/types"
import { motion } from "framer-motion"

interface CardContentProps {
  card: CardData
}

export function CardContent({ card }: CardContentProps) {
  return (
    <motion.div
      key={card.id}
      initial={{ opacity: 0, y: 10 }}
      animate={{ opacity: 1, y: 0 }}
      transition={{ duration: 0.3 }}
      className="reading-width"
    >
      {/* Image */}
      {card.image && (
        <div
          className="w-full h-[200px] sm:h-[240px] rounded-[20px] bg-cover bg-center mb-6"
          style={{ backgroundImage: `url(${card.image})` }}
        />
      )}

      {/* Title */}
      <h2 className="font-serif text-2xl sm:text-3xl font-bold text-[#1a1a1a] leading-snug mb-4">
        {card.title}
      </h2>

      {/* Body */}
      <p className="text-base text-[#525252] leading-relaxed mb-6">
        {card.body}
      </p>

      {/* Fact tag (for fact cards) */}
      {card.fact && (
        <div className="bg-[#f8f8f8] rounded-[16px] p-4 mb-6 border border-[#f0f0f0]">
          <p className="text-xs text-[#a3a3a3] uppercase tracking-wide font-medium mb-1">
            Did you know?
          </p>
          <p className="text-sm text-[#404040] leading-relaxed italic">
            {card.fact}
          </p>
        </div>
      )}

      {/* Comparison (for comparison cards) */}
      {card.comparisonA && card.comparisonB && (
        <div className="grid grid-cols-2 gap-3 mb-6">
          <div className="bg-[#f8f8f8] rounded-[16px] p-4 border border-[#f0f0f0]">
            <p className="text-xs text-[#a3a3a3] uppercase tracking-wide font-medium mb-1">Then</p>
            <p className="text-sm text-[#404040] leading-snug">{card.comparisonA}</p>
          </div>
          <div className="bg-[#f8f8f8] rounded-[16px] p-4 border border-[#f0f0f0]">
            <p className="text-xs text-[#a3a3a3] uppercase tracking-wide font-medium mb-1">Now</p>
            <p className="text-sm text-[#404040] leading-snug">{card.comparisonB}</p>
          </div>
        </div>
      )}

      {/* Options (for prediction, poll, question cards) */}
      {card.options && (
        <div className="space-y-2 mb-6">
          {card.options.map((option, i) => (
            <button
              key={i}
              className="w-full text-left p-4 rounded-[16px] border border-[#e4e4e4] bg-white text-sm text-[#404040] hover:border-[#1a1a1a] hover:bg-[#f8f8f8] transition-all duration-200 active:scale-[0.98]"
            >
              {option}
            </button>
          ))}
        </div>
      )}
    </motion.div>
  )
}
```

- [ ] **Step 3: Create card footer with audio controls and actions**

Write `components/learning/card-footer.tsx`:

```tsx
"use client"

import { Button } from "@/components/ui/button"
import { Headphones, Bookmark, Share2 } from "lucide-react"

export function CardFooter() {
  return (
    <div className="mt-auto pt-6">
      <div className="border-t border-[#f0f0f0] pt-4">
        <div className="flex items-center justify-center gap-2">
          <Button variant="ghost" size="icon" className="text-[#a3a3a3] hover:text-[#1a1a1a]">
            <Headphones className="h-5 w-5" />
          </Button>
          <Button variant="ghost" size="icon" className="text-[#a3a3a3] hover:text-[#1a1a1a]">
            <Bookmark className="h-5 w-5" />
          </Button>
          <Button variant="ghost" size="icon" className="text-[#a3a3a3] hover:text-[#1a1a1a]">
            <Share2 className="h-5 w-5" />
          </Button>
        </div>
      </div>
    </div>
  )
}
```

- [ ] **Step 4: Create swipeable card deck**

Write `components/learning/card-deck.tsx`:

```tsx
"use client"

import { useState, useRef } from "react"
import { motion, AnimatePresence, PanInfo } from "framer-motion"
import { CardContent as CardData } from "@/lib/types"
import { CardHeader } from "./card-header"
import { CardContent } from "./card-content"
import { CardFooter } from "./card-footer"

interface CardDeckProps {
  cards: CardData[]
}

export function CardDeck({ cards }: CardDeckProps) {
  const [currentIndex, setCurrentIndex] = useState(0)
  const containerRef = useRef<HTMLDivElement>(null)

  const handleDragEnd = (_: any, info: PanInfo) => {
    const threshold = 80
    if (info.offset.x < -threshold && currentIndex < cards.length - 1) {
      setCurrentIndex((i) => i + 1)
    } else if (info.offset.x > threshold && currentIndex > 0) {
      setCurrentIndex((i) => i - 1)
    }
  }

  return (
    <div className="flex flex-col min-h-[calc(100vh-120px)]">
      <CardHeader current={currentIndex} total={cards.length} />

      <div className="flex-1 flex items-start justify-center" ref={containerRef}>
        <AnimatePresence mode="wait">
          <motion.div
            key={currentIndex}
            drag="x"
            dragConstraints={{ left: 0, right: 0 }}
            dragElastic={0.3}
            onDragEnd={handleDragEnd}
            initial={{ opacity: 0, x: 60 }}
            animate={{ opacity: 1, x: 0 }}
            exit={{ opacity: 0, x: -60 }}
            transition={{ type: "spring", stiffness: 300, damping: 30 }}
            className="w-full bg-white rounded-[24px] p-6 shadow-elevate border border-[#f0f0f0] cursor-grab active:cursor-grabbing"
          >
            <CardContent card={cards[currentIndex]} />
            <CardFooter />
          </motion.div>
        </AnimatePresence>
      </div>
    </div>
  )
}
```

- [ ] **Step 5: Create learning flow page**

Write `app/learn/[topicId]/cards/page.tsx`:

```tsx
"use client"

import { useParams } from "next/navigation"
import { topics, learningCards } from "@/lib/mock-data"
import { CardDeck } from "@/components/learning/card-deck"
import Link from "next/link"
import { ArrowLeft } from "lucide-react"

export default function LearningPage() {
  const params = useParams()
  const topic = topics.find((t) => t.id === params.topicId)

  if (!topic) {
    return (
      <div className="flex items-center justify-center min-h-[60vh]">
        <p className="text-[#a3a3a3]">Topic not found</p>
      </div>
    )
  }

  return (
    <div>
      <Link
        href={`/learn/${topic.id}`}
        className="inline-flex items-center gap-1 text-sm text-[#a3a3a3] hover:text-[#1a1a1a] transition-colors mb-4"
      >
        <ArrowLeft className="h-4 w-4" />
        {topic.title}
      </Link>

      <CardDeck cards={learningCards} />
    </div>
  )
}
```

---

### Task 9: Audio Player Component

**Files:**
- Create: `components/learning/audio-player.tsx`

- [ ] **Step 1: Create mock audio player**

Write `components/learning/audio-player.tsx`:

```tsx
"use client"

import { useState, useEffect, useRef } from "react"
import { Play, Pause } from "lucide-react"

export function AudioPlayer() {
  const [isPlaying, setIsPlaying] = useState(false)
  const [progress, setProgress] = useState(0)
  const intervalRef = useRef<NodeJS.Timeout | null>(null)

  useEffect(() => {
    if (isPlaying) {
      intervalRef.current = setInterval(() => {
        setProgress((p) => {
          if (p >= 100) {
            setIsPlaying(false)
            return 0
          }
          return p + 0.5
        })
      }, 100)
    } else {
      if (intervalRef.current) clearInterval(intervalRef.current)
    }
    return () => {
      if (intervalRef.current) clearInterval(intervalRef.current)
    }
  }, [isPlaying])

  const togglePlay = () => setIsPlaying(!isPlaying)

  const formatTime = (seconds: number) => {
    const m = Math.floor(seconds / 60)
    const s = Math.floor(seconds % 60)
    return `${m}:${s.toString().padStart(2, "0")}`
  }

  const totalSeconds = 240 // 4 minutes narrated
  const elapsed = (progress / 100) * totalSeconds
  const remaining = totalSeconds - elapsed

  return (
    <div className="bg-[#f8f8f8] rounded-[24px] p-5 border border-[#f0f0f0]">
      <div className="flex items-center gap-4">
        {/* Play/Pause button */}
        <button
          onClick={togglePlay}
          className="flex-shrink-0 h-12 w-12 rounded-full bg-[#1a1a1a] text-white flex items-center justify-center hover:bg-[#333] transition-colors active:scale-95"
        >
          {isPlaying ? <Pause className="h-5 w-5 fill-current" /> : <Play className="h-5 w-5 fill-current ml-0.5" />}
        </button>

        {/* Progress */}
        <div className="flex-1 min-w-0">
          <div className="h-1.5 bg-[#e4e4e4] rounded-full overflow-hidden mb-2">
            <div
              className="h-full bg-[#1a1a1a] rounded-full transition-all duration-200"
              style={{ width: `${progress}%` }}
            />
          </div>
          <div className="flex justify-between text-xs text-[#a3a3a3]">
            <span>{formatTime(elapsed)}</span>
            <span>-{formatTime(remaining)}</span>
          </div>
        </div>
      </div>

      {/* Status */}
      <p className="text-xs text-[#a3a3a3] text-center mt-3">
        {isPlaying ? "Narrating..." : "Tap to listen"}
      </p>
    </div>
  )
}
```

---

### Task 10: Navigation Integration and Polish

**Files:**
- Modify: `app/page.tsx`
- Modify: `components/home/topic-card.tsx`
- Modify: `app/learn/[topicId]/cards/page.tsx`

- [ ] **Step 1: Add navigation from topic cards to detail page**

Edit `components/home/topic-card.tsx` — wrap the card in a Link:

Add `import Link from "next/link"` at top
Wrap the `motion.article` content:

```tsx
<Link href={`/learn/${topic.id}`} className="block">
  <motion.article
    whileTap={{ scale: 0.97 }}
    className="flex-shrink-0 w-[200px] sm:w-[220px] bg-white rounded-[24px] overflow-hidden shadow-card border border-[#f0f0f0] cursor-pointer hover:shadow-elevate transition-shadow duration-300"
  >
    {/* ... existing content ... */}
  </motion.article>
</Link>
```

- [ ] **Step 2: Add navigation from topic detail to learning flow**

Edit `app/learn/[topicId]/page.tsx` — make "Start Learning" button navigate to cards page:

Add `import { useRouter } from "next/navigation"` and update ActionBar usage or integrate routing.

Simplest approach: wrap the button in a Link:

```tsx
// In the topic detail page, replace the ActionBar
<div className="reading-width flex items-center gap-3 mb-8">
  <Button variant="outline" size="lg" className="flex-1 gap-2">
    <Bookmark className="h-4 w-4" />
    Save
  </Button>
  <Link href={`/learn/${topic.id}/cards`} className="flex-1">
    <Button size="lg" className="w-full gap-2">
      <Play className="h-4 w-4 fill-current" />
      Start Learning
    </Button>
  </Link>
</div>
```

- [ ] **Step 3: Add search routing (placeholder)**

Edit `components/home/search-bar.tsx` — make example tags navigate:

Add `import { useRouter } from "next/navigation"`
Replace `<button>` with:

```tsx
<button
  key={ex.query}
  onClick={() => router.push(`/learn/${ex.query}`)}
  className="text-sm text-[#a3a3a3] hover:text-[#1a1a1a] transition-colors duration-200 px-3 py-1 rounded-full hover:bg-[#f5f5f5]"
>
  {ex.label}
</button>
```

- [ ] **Step 4: Final build check**

```bash
cd rabbit-hole; npx next build
```

Expected: All pages compile and build successfully without errors.
