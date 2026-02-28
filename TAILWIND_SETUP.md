# Tailwind CSS v4 Configuration for CarbonPulse AI

## ✨ Glassmorphism Design System

This project uses **Tailwind CSS v4** with a custom dark theme and glassmorphism effects.

---

## 🎨 Core Glassmorphism Classes

### Standard Glass Card
```html
<div class="bg-white/5 backdrop-blur-md border border-white/10 rounded-2xl p-6 shadow-2xl">
  <!-- Content -->
</div>
```

**Breakdown**:
- `bg-white/5` - 5% white background (semi-transparent)
- `backdrop-blur-md` - Medium blur effect on background
- `border border-white/10` - 10% white border
- `rounded-2xl` - Large border radius (1rem)
- `shadow-2xl` - Extra large shadow
- `p-6` - Padding 1.5rem

---

## 🌈 Color System

### Background Colors
```css
/* Main background */
background: #0a0a0a; /* Deep charcoal black */

/* Card backgrounds */
bg-white/5    /* 5% transparency - standard cards */
bg-white/10   /* 10% transparency - hover states */
```

### Accent Colors

#### Emerald (Primary - Positive Data)
```html
<!-- Backgrounds -->
<div class="bg-emerald-500/20 border-emerald-500/30"></div>

<!-- Text -->
<span class="text-emerald-400"></span>

<!-- Gradients -->
<div class="bg-gradient-to-br from-emerald-500 to-green-600"></div>
```

#### Amber (Warnings & Solar)
```html
<div class="bg-amber-500/20 border-amber-500/30"></div>
<span class="text-amber-400"></span>
```

#### Rose (Alerts & Critical)
```html
<div class="bg-rose-500/20 border-rose-500/30"></div>
<span class="text-rose-400"></span>
```

#### Purple (AI/Predictions)
```html
<div class="bg-purple-500/20 border-purple-500/30"></div>
<span class="text-purple-400"></span>
```

#### Blue (Real-time Data)
```html
<div class="bg-blue-500/20 border-blue-500/30"></div>
<span class="text-blue-400"></span>
```

---

## 🎭 Transparency Levels

```html
<!-- Backgrounds -->
bg-white/5    - Subtle glass (main cards)
bg-white/10   - Medium glass (hover states)
bg-white/20   - Stronger glass (nav, buttons)

<!-- Borders -->
border-white/10   - Subtle borders (cards)
border-white/20   - Stronger borders (interactive)
border-white/30   - Prominent borders (accents)

<!-- Colors with transparency -->
bg-emerald-500/10  - Very subtle
bg-emerald-500/20  - Standard
bg-emerald-500/30  - Medium
bg-emerald-500/40  - Strong
```

---

## 🔲 Border Radius System

```html
rounded-lg    - 0.5rem  (small elements)
rounded-xl    - 0.75rem (buttons, badges)
rounded-2xl   - 1rem    (cards, panels)
rounded-full  - 50%     (badges, avatars)
```

---

## 💫 Shadow Effects

```html
<!-- Standard shadow -->
shadow-lg     - Large shadow

<!-- Extra large shadow -->
shadow-2xl    - Extra large shadow (main cards)

<!-- Colored shadows (custom) -->
style="box-shadow: 0 8px 32px 0 rgba(16, 185, 129, 0.15)"
```

### Colored Shadow Examples
```typescript
// In components
style={{
  boxShadow: '0 8px 32px 0 rgba(16, 185, 129, 0.15)' // Emerald
}}

// RGB values for shadows:
Emerald: rgba(16, 185, 129, 0.15)
Blue: rgba(59, 130, 246, 0.15)
Purple: rgba(168, 85, 247, 0.15)
Amber: rgba(251, 146, 60, 0.15)
```

---

## 🌊 Backdrop Blur

```html
backdrop-blur-sm    - Small blur (2px)
backdrop-blur       - Medium blur (8px)
backdrop-blur-md    - Large blur (12px) ← Most used
backdrop-blur-lg    - Extra large blur (16px)
backdrop-blur-xl    - Huge blur (24px)
```

**Best Practice**: Use `backdrop-blur-md` for cards, `backdrop-blur-xl` for navigation.

---

## 🎨 Gradient System

### Two-Color Gradients
```html
<!-- Emerald gradient (primary) -->
<div class="bg-gradient-to-br from-emerald-500 to-green-600"></div>

<!-- Purple gradient (AI) -->
<div class="bg-gradient-to-br from-purple-500 to-pink-500"></div>

<!-- Blue gradient (data) -->
<div class="bg-gradient-to-br from-blue-500 to-cyan-500"></div>

<!-- Amber gradient (solar) -->
<div class="bg-gradient-to-br from-amber-500 to-orange-500"></div>
```

### Text Gradients
```html
<h1 class="bg-gradient-to-r from-emerald-400 to-green-400 bg-clip-text text-transparent">
  CarbonPulse AI
</h1>
```

### Background Gradients with Transparency
```html
<div class="bg-gradient-to-r from-emerald-500/20 to-green-500/20"></div>
```

---

## 🎯 Complete Card Examples

### Standard Glass Card
```html
<div class="rounded-2xl bg-white/5 backdrop-blur-md border border-white/10 p-6 shadow-2xl">
  <h3 class="text-xl font-semibold text-white mb-2">Card Title</h3>
  <p class="text-gray-400 text-sm">Card description</p>
</div>
```

### Glass Card with Colored Border
```html
<div class="rounded-2xl bg-white/5 backdrop-blur-md border border-emerald-500/30 p-6 shadow-2xl">
  <!-- Emerald accent -->
</div>
```

### Alert Card (Rose)
```html
<div class="rounded-xl bg-rose-500/10 border border-rose-500/30 p-4">
  <p class="text-rose-400 font-semibold">⚠️ Alert Message</p>
</div>
```

### Success Card (Emerald)
```html
<div class="rounded-xl bg-emerald-500/10 border border-emerald-500/30 p-4">
  <p class="text-emerald-400 font-semibold">✅ Success Message</p>
</div>
```

---

## 🔘 Button Styles

### Primary Button
```html
<button class="px-4 py-2 rounded-xl bg-emerald-500 hover:bg-emerald-600 text-white font-medium transition-all shadow-lg">
  Click Me
</button>
```

### Glass Button
```html
<button class="px-4 py-2 rounded-xl bg-white/5 backdrop-blur-sm border border-white/20 hover:bg-white/10 text-white transition-all shadow-lg">
  Glass Button
</button>
```

### Icon Button
```html
<button class="p-2.5 rounded-xl bg-white/5 backdrop-blur-sm border border-white/20 hover:bg-white/10 transition-all shadow-lg">
  <Icon class="w-5 h-5 text-white" />
</button>
```

---

## 🏷️ Badge Styles

### Live Status Badge
```html
<div class="flex items-center gap-2 px-4 py-2 rounded-full bg-emerald-500/20 border border-emerald-500/30 backdrop-blur-sm shadow-lg">
  <div class="w-2.5 h-2.5 rounded-full bg-emerald-400 animate-pulse"></div>
  <span class="text-emerald-400 text-sm font-semibold">System Active</span>
</div>
```

### AI Feature Badge
```html
<div class="px-4 py-2 rounded-full bg-purple-500/20 border border-purple-500/30 backdrop-blur-sm">
  <span class="text-purple-400 text-sm font-medium">AI Active</span>
</div>
```

---

## 📊 Chart Container Style

```html
<div class="rounded-2xl bg-white/5 backdrop-blur-md border border-white/10 p-6 shadow-2xl">
  <div class="mb-6">
    <h3 class="text-xl font-semibold text-white">Chart Title</h3>
    <p class="text-sm text-gray-400">Chart subtitle</p>
  </div>
  
  <ResponsiveContainer width="100%" height={300}>
    {/* Chart */}
  </ResponsiveContainer>
</div>
```

---

## 🎨 Typography System

### Headings
```html
<h1 class="text-2xl font-bold text-white">Main Heading</h1>
<h2 class="text-xl font-semibold text-white">Section Heading</h2>
<h3 class="text-lg font-medium text-white">Subsection</h3>
```

### Body Text
```html
<p class="text-base text-gray-300">Normal text</p>
<p class="text-sm text-gray-400">Small text</p>
<p class="text-xs text-gray-500">Extra small text</p>
```

### Colored Text
```html
<span class="text-emerald-400 font-semibold">Success text</span>
<span class="text-amber-400 font-semibold">Warning text</span>
<span class="text-rose-400 font-semibold">Error text</span>
<span class="text-purple-400 font-semibold">AI/Prediction text</span>
```

---

## ⚡ Hover & Transition Effects

### Standard Hover
```html
<div class="hover:bg-white/10 transition-colors duration-200">
  <!-- Content -->
</div>
```

### Scale on Hover
```html
<div class="hover:scale-105 transition-transform duration-300">
  <!-- Metric card -->
</div>
```

### All Properties
```html
<button class="transition-all duration-300 hover:scale-105 hover:bg-emerald-600">
  Button
</button>
```

---

## 🌐 Navigation Bar Style

```html
<nav class="sticky top-0 z-50 backdrop-blur-xl bg-black/60 border-b border-white/10">
  <div class="max-w-[1600px] mx-auto px-6 py-4">
    <!-- Nav content -->
  </div>
</nav>
```

**Key properties**:
- `sticky top-0` - Stays at top on scroll
- `z-50` - Above other content
- `backdrop-blur-xl` - Strong blur
- `bg-black/60` - 60% black background
- `border-b border-white/10` - Subtle bottom border

---

## 📐 Layout & Spacing

### Container
```html
<div class="max-w-[1600px] mx-auto px-6 py-8">
  <!-- Dashboard content -->
</div>
```

### Grid Layouts
```html
<!-- 4-column responsive grid -->
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
  <!-- Cards -->
</div>

<!-- 2-column responsive grid -->
<div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
  <!-- Charts -->
</div>
```

### Spacing
```html
gap-3   - 0.75rem (small gaps)
gap-4   - 1rem    (medium gaps)
gap-6   - 1.5rem  (large gaps - default for grids)

mb-6    - Margin bottom 1.5rem
mb-8    - Margin bottom 2rem

p-4     - Padding 1rem
p-6     - Padding 1.5rem (standard card padding)
```

---

## 🎯 Responsive Design Breakpoints

```css
/* Tailwind default breakpoints */
sm:   640px   - Small devices
md:   768px   - Medium devices (tablets)
lg:   1024px  - Large devices (laptops)
xl:   1280px  - Extra large (desktops)
2xl:  1536px  - 2X large (large desktops)
```

### Usage Examples
```html
<!-- Hide on mobile, show on medium+ -->
<div class="hidden md:flex">...</div>

<!-- 1 column mobile, 2 tablet, 4 desktop -->
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
```

---

## 🔄 Animation Classes

### Pulse
```html
<div class="w-2.5 h-2.5 rounded-full bg-emerald-400 animate-pulse"></div>
```

### Spin
```html
<div class="animate-spin">⚙️</div>
```

---

## 💡 Pro Tips

### 1. **Consistent Transparency**
Always use `/5`, `/10`, `/20`, `/30` for transparency levels to maintain consistency.

### 2. **Shadow Hierarchy**
- Small elements: `shadow-lg`
- Cards: `shadow-2xl`
- Modals: `shadow-2xl` + colored shadow

### 3. **Backdrop Blur Performance**
Use `backdrop-blur-md` for most cases. Only use `backdrop-blur-xl` for nav/modals.

### 4. **Color Matching**
When using colored borders, match the background transparency:
```html
<!-- Good -->
<div class="bg-emerald-500/20 border border-emerald-500/30"></div>

<!-- Avoid -->
<div class="bg-emerald-500/20 border border-blue-500/30"></div>
```

### 5. **Text Contrast**
- White headings: `text-white`
- Gray body text: `text-gray-300` or `text-gray-400`
- Colored accents: Use `400` shade (e.g., `text-emerald-400`)

---

## 📦 Custom Scrollbar (in theme.css)

```css
.custom-scrollbar::-webkit-scrollbar {
  width: 6px;
}

.custom-scrollbar::-webkit-scrollbar-track {
  background: rgba(255, 255, 255, 0.05);
  border-radius: 3px;
}

.custom-scrollbar::-webkit-scrollbar-thumb {
  background: rgba(255, 255, 255, 0.2);
  border-radius: 3px;
}

.custom-scrollbar::-webkit-scrollbar-thumb:hover {
  background: rgba(255, 255, 255, 0.3);
}
```

---

## 🎨 Complete Color Reference

```typescript
// Emerald (Primary)
bg-emerald-400  text-emerald-400  border-emerald-400
bg-emerald-500  text-emerald-500  border-emerald-500

// Amber (Warning/Solar)
bg-amber-400    text-amber-400    border-amber-400
bg-amber-500    text-amber-500    border-amber-500

// Rose (Error/Critical)
bg-rose-400     text-rose-400     border-rose-400
bg-rose-500     text-rose-500     border-rose-500

// Purple (AI/Prediction)
bg-purple-400   text-purple-400   border-purple-400
bg-purple-500   text-purple-500   border-purple-500

// Blue (Real-time)
bg-blue-400     text-blue-400     border-blue-400
bg-blue-500     text-blue-500     border-blue-500

// Gray (Text/Neutral)
text-gray-300   text-gray-400   text-gray-500
bg-gray-700     bg-gray-800     bg-gray-900
```

---

## ✅ Quick Copy-Paste Components

### Metric Card Skeleton
```html
<div class="rounded-2xl bg-white/5 backdrop-blur-md border border-white/10 p-6 shadow-2xl hover:scale-105 transition-transform duration-300">
  <div class="flex items-start justify-between mb-4">
    <div class="p-3 rounded-xl bg-gradient-to-br from-emerald-500 to-green-600">
      <Icon class="w-6 h-6 text-white" />
    </div>
    <div class="text-sm font-semibold px-2 py-1 rounded-full bg-green-500/20 text-green-400">
      ↓ 5.8%
    </div>
  </div>
  <h3 class="text-gray-400 text-sm font-medium mb-2">Metric Title</h3>
  <div class="flex items-baseline gap-2">
    <span class="text-4xl font-bold text-white">1,250</span>
    <span class="text-gray-400 text-lg">kWh</span>
  </div>
</div>
```

### Alert Banner Skeleton
```html
<div class="p-4 rounded-xl bg-rose-500/10 border border-rose-500/30 flex items-start gap-3">
  <AlertTriangle class="w-5 h-5 text-rose-400" />
  <div>
    <p class="text-rose-400 font-semibold">Alert Title</p>
    <p class="text-rose-300/80 text-sm">Alert message details</p>
  </div>
</div>
```

---

**This glassmorphism design system creates a modern, professional SaaS aesthetic perfect for climate-tech startups!** 🚀
