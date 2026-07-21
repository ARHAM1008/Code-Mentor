# Design PRD (Product Design Requirements Document)

# CodeMentor – AI System Design Interview Platform

**Version:** 1.0
**Design System:** Premium AI SaaS
**Theme:** Dark Mode • Glassmorphism • Modern • Interactive

---

# 1. Design Vision

Create a premium AI SaaS experience that feels modern, intelligent, and professional.

The interface should inspire confidence and make users feel they are interacting with a senior software engineer rather than a basic chatbot.

Design inspiration should focus on clean layouts, smooth interactions, and immersive visuals without sacrificing usability.

---

# 2. Brand Identity

### Brand Name

**CodeMentor**

### Brand Personality

* Intelligent
* Professional
* Modern
* Trustworthy
* Innovative
* Developer-focused

### Brand Keywords

* AI
* Engineering
* Learning
* System Design
* Architecture
* Scalability

---

# 3. Color Palette

## Primary

* Deep Navy (#0F172A)
* Electric Blue (#3B82F6)
* Purple (#8B5CF6)

## Secondary

* Cyan (#06B6D4)
* Emerald (#10B981)

## Neutral

* Background: #020617
* Surface: #111827
* Border: rgba(255,255,255,0.08)
* Text Primary: #FFFFFF
* Text Secondary: #94A3B8

## Status Colors

* Success: Green
* Warning: Amber
* Error: Red
* Info: Blue

---

# 4. Typography

## Font Family

* Inter
* Geist
* Plus Jakarta Sans

## Font Scale

* Hero: 64px
* H1: 48px
* H2: 36px
* H3: 28px
* H4: 22px
* Body: 16px
* Caption: 14px

Guidelines:

* Consistent spacing
* High contrast
* Comfortable line height
* Bold headings with medium-weight body text

---

# 5. Design Principles

* Minimal yet expressive
* Consistent spacing
* Clear hierarchy
* Accessibility first
* Mobile responsive
* Smooth animations
* Fast interactions
* Reusable components

---

# 6. Visual Style

### Theme

* Dark Mode
* Glassmorphism
* Gradient accents
* Frosted panels
* Rounded corners (16–24px)
* Soft shadows
* Subtle borders

### Background

* Gradient mesh
* Animated particles
* Glow effects
* Floating geometric shapes

---

# 7. Landing Page

## Hero Section

Elements:

* Large headline
* Supporting text
* Primary CTA ("Start Practicing")
* Secondary CTA ("Explore Challenges")
* Animated 3D laptop
* Floating cubes
* Gradient background

Animations:

* Fade-in
* Floating motion
* Button hover effects
* Mouse parallax

---

## Features Section

Feature Cards:

* AI Interview
* Architecture Evaluation
* Follow-up Questions
* AI Scoring
* Analytics
* Portfolio

Card Design:

* Glass effect
* Icon
* Title
* Description
* Hover elevation

---

## How It Works

Three steps:

1. Choose Challenge
2. Submit Design
3. Receive AI Feedback

Timeline animation on scroll.

---

## Testimonials

* Student photo/avatar
* Name
* Role
* Review
* Star rating

---

## FAQ

Accordion layout with smooth expand/collapse animation.

---

## Footer

* Navigation links
* Contact
* Social icons
* Copyright
* Privacy & Terms

---

# 8. Authentication Pages

Pages:

* Login
* Register
* Forgot Password
* Reset Password

Layout:

* Split screen
* Illustration on one side
* Form on the other
* Glassmorphism card
* Floating background shapes

Components:

* Input fields
* Password visibility toggle
* Social login placeholders
* Validation messages

---

# 9. Dashboard Design

Widgets:

* Total Interviews
* Average Score
* Current Level
* Completed Challenges

Charts:

* Radar Chart
* Progress Line Chart
* Weekly Activity Bar Chart

Layout:

* Left sidebar
* Top navigation
* Main content
* Responsive grid

---

# 10. Challenge Library

Display:

* Search bar
* Filters
* Difficulty badges
* Category tags

Challenge Card:

* Title
* Difficulty
* Estimated time
* Short description
* Start button

---

# 11. Interview Form

Sections:

* Challenge overview
* Architecture selections
* Text areas
* Progress indicator
* Save draft
* Submit button

Validation:

* Required fields
* Inline errors
* Character counters

---

# 12. AI Feedback Page

Sections:

* Overall score
* Radar chart
* Strengths
* Weaknesses
* Recommendations
* Follow-up questions

Visual cues:

* Color-coded scores
* Expandable feedback cards
* Download/Share buttons (future)

---

# 13. Analytics Page

Metrics:

* Interview count
* Average score
* Skill trends
* Improvement over time

Charts:

* Radar
* Line
* Bar
* Doughnut

Filters:

* Date range
* Challenge
* Difficulty

---

# 14. User Profile

Displays:

* Avatar
* Name
* Email
* Bio
* Skill level
* Achievements
* Statistics

Actions:

* Edit profile
* Change password
* Delete account

---

# 15. Admin Dashboard

Navigation:

* Users
* Challenges
* Analytics
* AI Usage
* Leaderboard
* Settings

Widgets:

* Total users
* Active users
* Interviews today
* API usage
* Top challenges

---

# 16. Navigation System

### Desktop

* Left sidebar
* Sticky top bar
* Breadcrumbs

### Mobile

* Bottom navigation
* Hamburger menu
* Slide-out drawer

---

# 17. Component Library

Core Components:

* Buttons
* Inputs
* Cards
* Modals
* Dialogs
* Toasts
* Tables
* Tabs
* Accordions
* Tooltips
* Badges
* Avatars
* Skeleton loaders
* Empty states
* Pagination

All components should support light customization through design tokens.

---

# 18. Animation Guidelines

Library:

* Framer Motion

Effects:

* Page transitions
* Fade-in
* Slide-up
* Scale on hover
* Floating objects
* Number count-up
* Smooth accordion
* Button ripple
* Card elevation

Animation duration:

* 150–300 ms for interactions
* 500–800 ms for page transitions

---

# 19. 3D Experience

Technology:

* React Three Fiber
* Three.js

Scenes:

* Floating laptop
* Cubes
* Network nodes
* Abstract architecture blocks
* Particle field

Guidelines:

* Lightweight assets
* Maintain 60 FPS
* Graceful fallback on low-end devices

---

# 20. Responsive Design

Breakpoints:

* Mobile
* Tablet
* Laptop
* Desktop
* Wide screens

Requirements:

* Fluid grids
* Responsive typography
* Touch-friendly controls
* Optimized spacing

---

# 21. Accessibility

* WCAG 2.1 AA contrast
* Keyboard navigation
* Visible focus states
* ARIA labels
* Semantic HTML
* Screen reader compatibility

---

# 22. Empty States

Examples:

* No interview history
* No challenges found
* No analytics data

Each empty state includes:

* Illustration
* Message
* Call-to-action button

---

# 23. Loading States

* Skeleton cards
* Animated placeholders
* Progress bars
* Loading spinners

---

# 24. Error States

Examples:

* Network error
* API error
* Validation error
* Unauthorized access

Design:

* Friendly messaging
* Retry action
* Support link

---

# 25. Micro-Interactions

* Button hover glow
* Card lift
* Icon rotation
* Smooth toggles
* Success animations
* Toast notifications
* Form validation feedback

---

# 26. Design Tokens

* Color variables
* Typography scale
* Border radius
* Shadow presets
* Spacing scale (4px base)
* Animation durations
* Z-index layers

---

# 27. Design Deliverables

* High-fidelity UI screens
* Component library
* Design tokens
* User flow diagrams
* Responsive layouts
* Interaction specifications
* Accessibility checklist
* Icon library
* Illustration assets

---

# 28. Success Criteria

The design is considered successful when:

* Users can navigate intuitively with minimal learning.
* Pages load with smooth transitions and consistent visuals.
* The interface feels polished, modern, and premium.
* Components remain reusable and consistent.
* The experience is fully responsive and accessible.
* The visual identity reflects an AI-powered engineering platform.
