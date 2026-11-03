# Little Flower Academy — Landing Website

> *"Planting Little Dreams, Growing Bright Futures."*

A premium, visually engaging, child-centric educational academy landing website for **Little Flower Academy**. Crafted with HTML5, CSS3, and vanilla JavaScript without unnecessary heavy frameworks.

---

## 🌸 Visual Storytelling & Metaphors

The user interface integrates organic metaphors directly into the UI composition:
1. **The Learning Tree**: Children's growth, talents, and development represented through an interactive lush treehouse tree with 5 hanging values: *Learning, Creativity, Growth, Friendship, and Values*.
2. **The Magical Open Book**: Curiosity and boundless imagination, featuring a young girl reading as a glowing storybook fairytale castle rises into the sky with clouds, stars, and a rocket.
3. **The Stepping Stones Journey**: Individual developmental stages represented by milestones along a naturally winding trail:
   - Early Learning (2–4 Years)
   - Foundational Skills (4–6 Years)
   - Creative Explorers (6–8 Years)
   - STEM Discoverers (8+ Years)
   - Lifelong Readiness Signpost ("Confident Learners Ahead →")
4. **The Exploration Lab**: A cozy glowing tent with books, lantern, globe, and telescope, paired with real photographs of children engaged in Creative Arts, Skill Building, and Outdoor Play.
5. **The Hot-Air Balloon & Fairytale Hill**: A scenic storybook conclusion with children flying high in an exploration hot-air balloon, looking out toward the academy on a rolling green hill.

---

## 🎨 Color System & Design Tokens

| Token | Hex | Role |
| :--- | :--- | :--- |
| **Primary** | `#48215F` | Deep botanical purple for branding, primary CTA buttons, and titles |
| **Secondary** | `#FFC94A` | Warm sunshine yellow for highlights, active states, and glowing badges |
| **Accent Coral** | `#F47778` | Playful coral for accents and micro-details |
| **Botanical Green**| `#72A96A` | Growth green for sprout milestones, success badges, and icons |
| **Soft Mint** | `#E4F3E6` | Section backdrop for philosophy and approach |
| **Warm Cream** | `#FFF9EE` | Storybook cream for cards, badges, and warm surfaces |
| **Background** | `#FFFEFC` | Off-white canvas background |
| **Text Primary** | `#29213A` | High-contrast readable plum text |
| **Text Muted** | `#6B627E` | Warm secondary descriptive copy |

---

## 🔤 Typography

- **Headings**: `Fredoka` (Google Fonts) — Friendly, rounded, highly expressive and warm.
- **Body**: `Nunito` (Google Fonts) — Clear, comfortable line height, rounded, and natural.
- **Labels & Badges**: `Nunito Sans` — Clean uppercase badges and tags.

---

## 📁 Project Structure

```text
Little Flower Academy/
│
├── index.html                  # Semantic, accessible HTML5 single-page structure
├── README.md                   # Complete architectural and operational documentation
│
├── images/                     # Extracted, transparent sprites & photography
│   ├── hero-illustration.png   # Girl with glowing magical castle & book
│   ├── learning-tree.png       # Learning treehouse tree with 5 branch signs
│   ├── milestone-early-learning.png
│   ├── milestone-foundational-skills.png
│   ├── milestone-creative-explorers.png
│   ├── milestone-stem-discoverers.png
│   ├── milestone-signpost.png  # Confident Learners Ahead wooden sign
│   ├── exploration-tent.png    # Tent with lantern, globe, telescope, books
│   ├── feature-icon-compass.png
│   ├── feature-icon-shield.png
│   ├── feature-icon-plant.png
│   ├── feature-icon-mountain.png
│   ├── activity-creative-arts.png
│   ├── activity-skill-building.png
│   ├── activity-outdoor-play.png
│   ├── avatar-priya.png
│   ├── hot-air-balloon.png     # Flying balloon with two waving children
│   └── school-hill.png         # Academy schoolhouse on rolling hill
│
├── css/
│   ├── style.css               # Core design system, components, section layouts & modals
│   ├── animations.css          # Keyframe animations, pulse glows, and entrance reveals
│   └── responsive.css          # Responsive breakpoints (1024px, 768px, 480px, 360px)
│
└── js/
    ├── main.js                 # Sticky nav, mobile drawer, modals, form validations
    ├── animations.js           # IntersectionObserver scroll triggers and micro-parallax
    └── interactions.js         # Interactive tree pins, program modal, and testimonial carousel
```

---

## ⚡ Interactive Features

1. **Floating Sticky Navigation**:
   - Translucent frosted glass effect on scroll (`backdrop-filter: blur(14px)`).
   - Dynamic active section spy (`IntersectionObserver`).
   - Mobile slide-in drawer with backdrop blur.

2. **The Interactive Learning Tree**:
   - 5 Pulsing pin hotspots placed on each wooden signboard of the tree.
   - Synchronized sidebar buttons that highlight corresponding branches.
   - Dynamic content card displaying the pedagogical definition of each value.

3. **Stepping Stones Program Modals**:
   - Clicking "Explore More →" on any milestone stone opens an accessible program modal displaying curriculum highlights, schedule options, and direct enrollment routing.

4. **Testimonials Carousel**:
   - Smooth slide transition.
   - Previous/Next button controls and dot indicators.
   - Touch/swipe support on mobile and tablet devices.
   - Auto-rotation with pause on mouse hover.

5. **Parent Admissions & Enquiry Modal**:
   - Modal dialog with parent information, child age, program dropdown, and questions.
   - Animated confirmation feedback upon submission.

---

## 🚀 How to Run Locally

Start the Vite development server:

```bash
npm run dev
```

You will see:
```text
  VITE v8.3.5  ready in 200 ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
  ➜  press h + enter to show help
```

### Production Build & Preview
```bash
# Build production bundle
npm run build

# Preview production build
npm run preview
```

