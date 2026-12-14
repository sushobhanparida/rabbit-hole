# Rabbit Hole Home Screen and Learning Flow Design Document

## Overview
This document details the implementation plan for the Home Screen and Learning Flow of the Rabbit Hole mobile-first web application, focusing on the premium, editorial experience inspired by Arc Browser and Linear.

## Tech Stack
- Next.js 14 with App Router
- TypeScript
- Tailwind CSS (heavily customized)
- Shadcn/ui (as base components with extensive customization)
- Mobile-first responsive design approach
- Framer Motion for animations (if needed)

## Design System Implementation

### Visual Style
- **Background:** Pure white (#FFFFFF)
- **Typography:**
  - UI: Google Sans (sans-serif)
  - Content/Titles: Serif font (e.g., Merriweather)
- **Colors:**
  - Neutral grays for text and borders
  - Charcoal text: #1A1A1A or similar
  - Subtle gradients only for featured content
  - No bright colors or Duolingo-style gamification
- **Rounded Corners:** 24px+ on all cards and containers
- **Shadows:** Soft, elevated shadows for floating card effect
- **Whitespace:** Generous padding and spacing for premium, editorial feel

## Home Screen Design

### Header Section
- **Greeting:** "Hello, [Username]!" (mock data)
- **Profile Avatar:** Circular container (40x40px) with user initials or image
- **Layout:** Flex container with `justify-content: space-between` and `align-items: center`

### Primary Search
- **Input:** Large search field with:
  - Placeholder: "What do you want to learn today?"
  - Rounded corners: 24px+
  - Padding: Generous vertical and horizontal spacing
  - Subtle border: neutral gray
  - Focus ring: soft shadow or thin colored ring
- **Examples:** Displayed below input as:
  - Clickable text tags or simple links
  - Neutral gray color with hover effect
  - Examples: "Why Concorde Failed", "The Fermi Paradox", "How GPS Works"

### Content Sections
Each section follows this pattern:
- **Section Title:** Text label (e.g., "Continue Learning", "Trending Rabbit Holes")
- **Horizontally Scrollable Card Container:**
  - CSS: `overflow-x: auto`, `scroll-snap-type: x mandatory`
  - Hidden scrollbar for clean appearance
  - Cards spaced with generous gaps

#### Card Design (Shared across sections)
- **Dimensions:** Consistent height and width ratio
- **Rounded Corners:** 24px+
- **Shadow:** Soft elevation shadow
- **Hover Effect:** Subtle lift or shadow intensification
- **Image Display:** Topic cover image with rounded corners matching card
- **Content Layout:**
  - Topic title (Google Sans, medium weight)
  - Metadata row (duration, progress, creator info as applicable)
  - Visual indicators specific to section type

#### Section-Specific Cards

**Continue Learning Cards:**
- Topic image (top portion)
- Progress indicator (circular bar showing completion %)
- Time remaining text (e.g., "5 min left")

**Trending Rabbit Holes Cards:**
- Topic image
- Topic title
- Estimated duration (e.g., "5 min")
- Completion count (e.g., "1.2K completed")
- Creator avatar and name

**Created by the Community Cards:**
- Identical styling to Trending section
- Community-focused metadata

## Learning Flow Design

### Topic Detail Screen
- **Hero Image:** Full-width image with 24px+ bottom rounded corners
- **Topic Title:** Serif font, large size, generous line height
- **Short Description:** Neutral gray, readable line length
- **Metadata Badges:**
  - Duration (e.g., "5 min")
  - Card count (e.g., "12 cards")
  - Separated by dots or thin dividers
- **Creator Section:**
  - Avatar (small circular)
  - Creator name
- **Action Buttons:**
  - Save Button: Outline style with icon + text
  - Start Learning CTA: Filled premium button (subtle gradient or solid)

### Learning Experience (Horizontal Swipeable Cards)

#### Card Container
- **Rounded Corners:** 24px+ on all sides
- **Shadow:** Elevated floating appearance
- **Padding:** Generous internal spacing
- **Background:** White
- **Animation:** Smooth horizontal transition with momentum and snapping

#### Card Header
- **Progress Bar:** Thin rectangle (2-4px height) showing progress through deck
- **Card Counter:** "X of Y" format in neutral typography, centered or right-aligned

#### Card Content Area
- **Maximum Width:** Constrained for optimal reading (~450px-600px)
- **Padding:** Generous horizontal and vertical spacing
- **Typography Hierarchy:**
  - Title: Serif font, large size
  - Body: Google Sans, medium size, comfortable line height (1.6-1.8)
- **Content Types:**
  - **Hero Image/Infographic:** Full-width visual with rounded top corners
  - **Text Sections:** Well-formatted paragraphs with proper hierarchy
  - **Specialized Layouts:** Timeline, diagram, comparison as needed

#### Card Footer
- **Flex Container:** Evenly spaced action buttons
- **Audio Controls:**
  - Play/Pause toggle button (icon)
  - Progress indicator (thin bar)
  - Time remaining display
- **Action Buttons (Icon + Tooltip):**
  - Save Card: Bookmark icon
  - Share Card: Share icon

#### Interaction Details
- **Swipe Gesture:** Horizontal drag with momentum and snap-to-card
- **Animation:** Spring-based transition between cards
- **Touch Feedback:** Subtle scale or opacity change on press
- **Accessibility:** Swipe alternatives (arrow buttons or keyboard navigation)

#### Card Variants (Implementations)
1. **Hook Card:** Compelling opening statement with minimal visual
2. **Fact Card:** Informational content with supporting image/icon
3. **Timeline Card:** Horizontal timeline visualization with markers
4. **Diagram Card:** Educational diagram, chart, or illustration
5. **Comparison Card:** Side-by-side comparison layout
6. **Prediction Card:** Interactive element asking for user input/opinion
7. **Poll Card:** Simple voting mechanism with visual results
8. **Interactive Question Card:** Quiz-style question with answer options

### Audio Mode Experience
- **Playback Controls:**
  - Large play/pause button
  - Progress bar showing current position
  - Time elapsed / time remaining display
- **Auto-advance Simulation:** When audio plays, automatically advance cards
- **Visual Indicator:** Animated progress during playback
- **Background Audio Simulation:** Mock audio that continues during interaction

## Component Architecture

### Reusable Components
1. **Avatar:** Circular image/initials component
2. **PremiumButton:** Custom button with premium styling (outline/filled variants)
3. **SearchInput:** Large, premium styled search component
4. **TopicCard:** Reusable card component with variants for different sections
5. **LearningCardContainer:** Wrapper for swipeable card experience
6. **LearningCard:** Individual card with content type variations
7. **ProgressBar:** Thin progress indicator (used in multiple places)
8. **AudioControls:** Playback control component
9. **SectionHeader:** Title component for page sections
10. **HorizontalScrollWrapper:** Reusable horizontally scrollable container

### Data Structures (Mock Data)
- **Topic Array:** Objects with id, title, image, duration, cardCount, completionCount, creator info
- **Learning Card Array:** Objects with id, type (hook, fact, timeline, etc.), title, content, media assets
- **User Mock Data:** Name, avatar, progress stats

## Implementation Approach

### Project Setup
1. Initialize Next.js 14 with TypeScript
2. Configure Tailwind CSS with custom premium design tokens
3. Set up shadcn/ui as base component library
4. Configure Framer Motion for animations (if needed)
5. Create component folder structure

### Development Sequence
1. **Foundation:** Set up project, styling globals, reusable primitives
2. **Home Screen:**
   - Header component
   - Search component
   - Topic card component
   - Section components (Continue Learning, Trending, Community)
   - Horizontal scroll implementation
3. **Topic Detail Screen:**
   - Layout with hero image, metadata, actions
   - Styling for premium typography and spacing
4. **Learning Flow:**
   - Card container with swipe implementation
   - Individual card variants
   - Header with progress and counter
   - Footer with audio controls and actions
   - Audio mode simulation
5. **Integration:** Connect mock data, implement navigation between screens

### Styling Strategy
- **Custom CSS Variables:** Define premium design system tokens
- **Shadcn/ui Customization:** Override base components extensively
- **Tailwind Utilities:** Use for layout, spacing, responsive design
- **Premium Classes:** Create custom classes for consistent premium styling
- **Dark Mode:** Not implemented (light mode only as specified)

### Animation & Interactions
- **Framer Motion:** For card transitions, hover effects, micro-interactions
- **CSS Transitions:** For simpler state changes (buttons, inputs)
- **Touch Events:** Custom handling for swipe gestures with momentum
- **Accessibility:** Ensure keyboard navigation and screen reader compatibility

## Performance Considerations
- **Image Optimization:** Use Next.js Image component with appropriate sizing
- **Code Splitting:** Route-based splitting for different screens
- **Bundle Size:** Monitor and optimize third-party dependencies
- **Rendering:** Client-side rendering sufficient for this interactive experience
- **Prefetching:** Leverage Next.js prefetching for anticipated navigation

## Quality Attributes
- **Responsiveness:** Mobile-first design that scales to tablet/desktop
- **Touch Optimization:** Appropriate touch targets (48px minimum)
- **Reading Comfort:** Optimal line lengths, spacing, and typography
- **Premium Feel:** Consistent attention to detail, animations, and micro-interactions
- **Accessibility:** Semantic HTML, ARIA labels where needed, keyboard navigation

## Open Questions for Implementation
1. Swipe library choice: Custom CSS scroll-snap vs. specialized library (react-swipeable, etc.)
2. Animation depth: Basic CSS transitions vs. Framer Motion for complex interactions
3. Data fetching strategy: All mock data in-memory vs. simulated async fetching
4. Audio simulation: Simple state toggle vs. more complex timing simulation

## Files to Create
- `components/ui/` - Customized shadcn/ui components
- `components/HomeScreen/` - Home screen specific components
- `components/TopicDetail/` - Topic detail screen components
- `components/LearningFlow/` - Learning experience components
- `lib/mockData.js` - Mock data structures for topics and learning cards
- `styles/` - Custom CSS and Tailwind configuration
- `app/` - Next.js app router pages and layout

---
*Design approved and ready for implementation planning.*