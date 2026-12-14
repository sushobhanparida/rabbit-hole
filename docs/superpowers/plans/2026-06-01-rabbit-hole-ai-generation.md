# Rabbit Hole AI-Generated Learning Flow — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use subagent-driven-development or executing-plans to implement this plan task-by-task.

**Goal:** Build an AI-powered content generation pipeline where NVIDIA NIM generates structured learning flows from topic titles, with rich markdown rendering, quiz scoring, progress persistence, and a completion → discovery loop.

**Architecture:** Next.js API route proxies to NVIDIA NIM (llama-3.3-nemotron-super-49b). Structured JSON output validated and returned to client. Zustand store persists progress to localStorage. react-markdown for rich text rendering.

**Tech Stack:** Next.js 16, TypeScript, Tailwind v4, NVIDIA NIM API, react-markdown, remark-gfm, Zustand, Zod

---

## File Map

```
rabbit-hole/
├── .env.local                                    # NVIDIA_NIM_API_KEY
├── app/
│   ├── api/
│   │   └── generate/
│   │       └── route.ts                          # NIM proxy API route
│   ├── learn/[topicId]/cards/page.tsx            # Modified: calls generator, manages phases
│   └── globals.css                               # Modified: add @plugin "@tailwindcss/typography"
├── components/
│   ├── rich-text/
│   │   └── markdown-renderer.tsx                 # react-markdown wrapper
│   ├── generation/
│   │   ├── loading-state.tsx                      # Skeleton card placeholders
│   │   └── error-state.tsx                        # Error + retry button
│   ├── quiz/
│   │   ├── quiz-screen.tsx                        # Full quiz flow
│   │   └── quiz-question.tsx                      # Single question card
│   ├── completion/
│   │   ├── completion-screen.tsx                  # Score + XP + discovery
│   │   └── connected-topics.tsx                   # "Where next?" grid
│   └── learning/
│       ├── card-deck.tsx                          # Modified: phase state machine
│       └── card-content.tsx                       # Modified: MarkdownRenderer, timeline, comparison, interactive
├── lib/
│   ├── types.ts                                   # Modified: enriched interfaces
│   ├── mock-data.ts                               # Modified: LearningFlow format
│   ├── generator.ts                               # Client-side generation caller
│   ├── prompts.ts                                 # NIM system prompt
│   └── store.ts                                   # Zustand store
└── components/providers/
    └── store-provider.tsx                          # Zustand hydration wrapper
```

## Task List

### Task 1: Revise Type System
Enrich `CardContent`, add `LearningFlow`, `Quiz`, `ConnectedTopic` interfaces.

### Task 2: Markdown Renderer
Install react-markdown, add @tailwindcss/typography plugin, create MarkdownRenderer.

### Task 3: NVIDIA API Route + .env.local
Create .env.local with API key, build POST /api/generate route.

### Task 4: System Prompt
Build prompt function that instructs NIM to output valid LearningFlow JSON.

### Task 5: Client Generator
generateLearningFlow() that calls /api/generate.

### Task 6: Loading + Error States
Skeleton placeholders and error with retry button.

### Task 7: Rich Card Content
Update CardContent to use MarkdownRenderer, timeline/comparison/interactive layouts.

### Task 8: Quiz Screen
Multiple choice with progress, answer validation, explanation reveal.

### Task 9: Completion Screen
Score, XP, connected topics grid.

### Task 10: Wire CardDeck Flow
Phase transitions: loading → learning → quiz → completion.

### Task 11: Zustand Store
Persist progress, XP, completed topics to localStorage.

### Task 12: Refresh Mock Data
Convert to LearningFlow format for dev without API.
