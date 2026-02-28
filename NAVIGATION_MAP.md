# 🗺️ CarbonPulse AI - Navigation Map

## Visual Site Structure

```
┌─────────────────────────────────────────────────────────────────────┐
│                     CARBONPULSE AI HEADER                           │
│  [Logo] CarbonPulse AI        [● System Active]      [Campus ▼] [👤]│
├─────────────────────────────────────────────────────────────────────┤
│  📊 Dashboard  │ ⚡ Energy  │ 💧 Water  │ ⚙️ Policy  │ 🏆 Board  │ 🔔 Alerts │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Page Hierarchy

```
CarbonPulse AI Dashboard
│
├── 📊 Dashboard (/)
│   ├── Hero Metrics
│   │   ├── Energy Consumption
│   │   ├── Water Usage
│   │   ├── CO₂ Emissions
│   │   └── Cost Saved
│   ├── CO₂ Savings Banner
│   ├── Predictive Energy Panel
│   └── Water Leak Panel
│
├── ⚡ Energy Analytics (/energy)
│   ├── Statistics Cards
│   │   ├── Current Load
│   │   ├── Peak Demand
│   │   └── Solar Generation
│   ├── Predictive Energy Panel
│   ├── Building Distribution
│   └── Scalability Metrics
│
├── 💧 Water Management (/water)
│   ├── Statistics Cards
│   │   ├── Total Usage
│   │   ├── Active Alerts
│   │   ├── System Health
│   │   └── Monthly Trend
│   ├── Leak Detection Panel
│   ├── Zone-wise Consumption
│   └── Conservation Tips
│
├── ⚙️ Policy Simulator (/policy)
│   ├── Info Banner
│   ├── Policy Controls
│   │   ├── AC Reduction Slider
│   │   ├── Solar Offset Slider
│   │   └── No-Vehicle Toggle
│   ├── Savings Dashboard
│   ├── Pre-configured Scenarios
│   └── Impact Projections
│
├── 🏆 Leaderboard (/leaderboard)
│   ├── Top Performers Banner
│   ├── Rankings Table
│   ├── Performance Insights
│   ├── Rewards & Incentives
│   └── Monthly Challenge
│
└── 🔔 Alerts (/alerts)
    ├── Filter Buttons
    ├── Alert Statistics
    ├── Alert Feed
    ├── Alert Preferences
    ├── Analytics Metrics
    └── Quick Actions
```

---

## User Flow Diagram

### New User Journey

```
START
  ↓
[Landing on Dashboard]
  ↓
View Hero Metrics → See Real-time Updates → Notice AI Badges
  ↓
[Explore Navigation]
  ↓
Click "Policy Simulator" → Most Interactive
  ↓
Move Sliders → See Instant Results → Understand Impact
  ↓
Click "Leaderboard"
  ↓
View Rankings → Check Rewards → See Challenges
  ↓
Click "Energy Analytics"
  ↓
View Predictions → Check Anomalies → See Distribution
  ↓
Click "Alerts"
  ↓
Filter Alerts → Configure Preferences → Take Actions
  ↓
Return to Dashboard → Select Different Campus
  ↓
END
```

---

## Page Components Matrix

| Component | Dashboard | Energy | Water | Policy | Leaderboard | Alerts |
|-----------|-----------|--------|-------|--------|-------------|--------|
| **MetricCard** | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ |
| **PredictiveEnergyPanel** | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| **WaterLeakPanel** | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ |
| **EnhancedPolicySimulator** | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ |
| **EnhancedLeaderboard** | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ |
| **AlertCenter** | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| **ScalabilitySection** | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ |
| **AI Badges** | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |

---

## Navigation Patterns

### Desktop Navigation

```
┌────────────────────────────────────────────────────────────────┐
│  Header (Logo, Status, Campus, Profile)                       │
├────────────────────────────────────────────────────────────────┤
│  [Dashboard] [Energy] [Water] [Policy] [Leaderboard] [Alerts] │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│                      PAGE CONTENT                              │
│                                                                │
├────────────────────────────────────────────────────────────────┤
│  Footer (Branding, Subscription)                              │
└────────────────────────────────────────────────────────────────┘

Navigation: Horizontal tabs
Active: Emerald background + border
Hover: Light background
Click: Navigate to page
```

### Mobile Navigation

```
┌─────────────────────────────────┐
│  Logo  [● Active]  [Campus] [☰] │
├─────────────────────────────────┤
│  [Menu opened when ☰ clicked]  │
│  ┌───────────────────────────┐ │
│  │  📊 Dashboard            │ │
│  │  ⚡ Energy Analytics     │ │
│  │  💧 Water Management     │ │
│  │  ⚙️ Policy Simulator     │ │
│  │  🏆 Leaderboard          │ │
│  │  🔔 Alerts               │ │
│  └───────────────────────────┘ │
├─────────────────────────────────┤
│         PAGE CONTENT            │
├─────────────────────────────────┤
│  Footer                         │
└─────────────────────────────────┘

Navigation: Hamburger menu
Tap ☰: Menu slides down
Select: Navigate + auto-close
```

---

## Feature Access Map

### Quick Access by Goal

**"I want to see overall performance"**
→ Dashboard (/)

**"I need to check energy usage patterns"**
→ Energy Analytics (/energy)

**"I suspect a water leak"**
→ Water Management (/water)

**"I want to plan sustainability policies"**
→ Policy Simulator (/policy)

**"I want to see hostel competition"**
→ Leaderboard (/leaderboard)

**"I need to check recent alerts"**
→ Alerts (/alerts)

---

## Data Flow Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                    useSimulatedData Hook                     │
│                  (Updates every 5 seconds)                   │
└──────────────────────┬───────────────────────────────────────┘
                       │
        ┌──────────────┼──────────────┐
        │              │              │
        ▼              ▼              ▼
  ┌─────────┐    ┌─────────┐    ┌─────────┐
  │Dashboard│    │ Energy  │    │  Water  │
  │  Page   │    │Analytics│    │ Mgmt    │
  └─────────┘    └─────────┘    └─────────┘
        │              │              │
        └──────────────┼──────────────┘
                       │
                       ▼
             ┌──────────────────┐
             │   Components     │
             │ - MetricCard     │
             │ - EnergyPanel    │
             │ - WaterPanel     │
             └──────────────────┘
```

---

## Campus Selection Flow

```
User selects campus from dropdown
         │
         ▼
┌────────────────────┐
│  Layout Component  │
│  State Updates     │
└────────┬───────────┘
         │
         ├─→ Main Campus
         ├─→ North Campus
         ├─→ South Campus
         └─→ Central Campus
         │
         ▼
State persists across page navigation
         │
         ▼
All pages use selected campus context
(Currently simulated data)
```

---

## Alert Filter Flow

```
User on /alerts page
         │
         ▼
Click filter button
         │
    ┌────┴────┐
    │         │
    ▼         ▼
  All    Critical
    │         │
    ▼         ▼
 Warning    Info
    │
    ▼
Alert list updates
    │
    ▼
Show filtered results
```

---

## Policy Simulator Interaction

```
User moves slider
         │
         ▼
onChange event fires
         │
         ▼
State updates (AC/Solar/Vehicle)
         │
         ▼
Calculate new values:
  - Energy Saved
  - CO₂ Reduced
  - Money Saved
  - Trees Equivalent
         │
         ▼
Results update INSTANTLY
         │
         ▼
User sees impact
```

---

## Leaderboard Ranking Logic

```
Collect data from all hostels
         │
         ▼
Calculate composite score:
  - Energy per Student (weight: 30%)
  - Water per Capita (weight: 25%)
  - Leakage Score (weight: 20%)
  - CO₂ Saved (weight: 25%)
         │
         ▼
Sort by score (lower is better)
         │
         ▼
Assign ranks 1-5
         │
         ▼
Award badges:
  Rank 1 → Gold 🏆
  Rank 2 → Silver 🥈
  Rank 3 → Bronze 🥉
  Rank 4-5 → Standard
         │
         ▼
Display in table
```

---

## Responsive Breakpoints Map

```
0px                640px         768px        1024px       1280px
│─────────Mobile────│──Tablet──│──Laptop──│───Desktop────│
│                   │           │          │              │
│ 1 column grid     │ 2 columns │ Mixed    │ 4 columns    │
│ Hamburger menu    │ Tablet nav│ Desktop  │ Full layout  │
│ Stacked cards     │ 2-col grid│ nav tabs │ Wide cards   │
│                   │           │          │              │

Components adapt:
- Navigation: ☰ menu → Horizontal tabs
- Grids: 1 col → 2 col → 4 col
- Cards: Full width → Half width → Quarter width
- Charts: Compact → Full featured
```

---

## Color-Coded Sections

```
Dashboard Page
├── 🟢 Emerald: Hero metrics, savings
├── 🔵 Blue: Energy panel
└── 🔵 Cyan: Water panel

Energy Analytics
├── 🟡 Yellow/Orange: Energy stats
├── 🔵 Blue: Current load
└── 🟣 Purple: Peak demand

Water Management
├── 🔵 Blue/Cyan: Water stats
├── 🟡 Amber: Warnings
└── 🔴 Rose: Critical leaks

Policy Simulator
├── 🟣 Purple/Pink: Main theme
├── 🟢 Emerald: Savings results
└── 🔵 Blue: Scenarios

Leaderboard
├── 🟢 Emerald: Top performers
├── 🟡 Gold: #1 rank
├── ⚪ Silver: #2 rank
└── 🟠 Bronze: #3 rank

Alerts
├── 🔴 Rose: Critical
├── 🟡 Amber: Warning
├── 🔵 Blue: Info
└── 🟢 Emerald: Success
```

---

## Component Reusability Matrix

### Shared Components

**MetricCard**
- Used in: Dashboard, Energy, Water, Alerts
- Props: icon, title, value, unit, trend, color, delay
- Variants: 4 color themes

**PredictiveEnergyPanel**
- Used in: Dashboard, Energy
- Props: data, anomalyDetected
- Features: Linear regression, anomaly detection

**WaterLeakPanel**
- Used in: Dashboard, Water
- Props: data, leakProbability
- Features: Flow chart, risk assessment

### Page-Specific Components

**EnhancedPolicySimulator**
- Used in: Policy page only
- Interactive sliders and toggles

**EnhancedLeaderboard**
- Used in: Leaderboard page only
- Ranking table with badges

**AlertCenter**
- Used in: Alerts page only
- Scrollable alert feed

**ScalabilitySection**
- Used in: Energy page only
- Infrastructure metrics

---

## State Management Overview

```
Global State (in Layout)
├── selectedCampus: string
└── mobileMenuOpen: boolean

Page-Level State
├── Dashboard: none (uses hook)
├── Energy: none (uses hook)
├── Water: none (uses hook)
├── Policy: AC%, Solar%, Vehicle boolean
├── Leaderboard: none (static)
└── Alerts: selectedFilter

Shared Hook (useSimulatedData)
├── energy_kwh: number
├── water_liters: number
├── co2_today: number
├── cost_saved: number
├── anomaly_detected: boolean
├── leak_probability: number
├── net_zero_progress: number
└── solar_generation: number
```

---

## URL Structure

```
Base URL: http://localhost:5173

Routes:
├── /                    → Dashboard Page
├── /energy             → Energy Analytics Page
├── /water              → Water Management Page
├── /policy             → Policy Simulator Page
├── /leaderboard        → Leaderboard Page
└── /alerts             → Alerts Page

Deep Linking: ✅ Supported
Browser Back/Forward: ✅ Works
Bookmarking: ✅ Enabled
```

---

## Mobile Gesture Guide

```
Tap Logo → Return to Dashboard
Tap ☰ → Open menu
Tap menu item → Navigate + close menu
Tap outside menu → Close menu
Swipe left/right → No effect (use nav)
Pull to refresh → Standard browser behavior
Pinch zoom → Disabled (fixed layout)
```

---

## Accessibility Map

```
Keyboard Navigation
├── Tab → Move through interactive elements
├── Enter → Activate buttons/links
├── Space → Toggle switches
├── Arrow keys → Move sliders
└── Esc → Close mobile menu

Screen Reader
├── Logo → "CarbonPulse AI, link to home"
├── Nav items → "Dashboard, current page" / "Energy Analytics, link"
├── Metrics → "Energy consumption: 1250 kilowatt hours, trending down 3.2%"
├── Alerts → "Critical alert: Water leak detected in Block B"
└── Buttons → "Toggle No-Vehicle Day, currently disabled"

ARIA Labels
✅ Navigation landmarks
✅ Button roles
✅ Alert regions
✅ Live regions for updates
```

---

## Performance Map

```
Page Load Times (Estimated)
├── Dashboard: ~800ms (4 components)
├── Energy: ~600ms (3 components)
├── Water: ~500ms (2 components)
├── Policy: ~400ms (1 component)
├── Leaderboard: ~500ms (1 component, table)
└── Alerts: ~450ms (1 component, list)

Bundle Size
├── Main chunk: ~250KB (shared)
├── Dashboard chunk: ~45KB
├── Energy chunk: ~38KB
├── Water chunk: ~30KB
├── Policy chunk: ~25KB
├── Leaderboard chunk: ~32KB
└── Alerts chunk: ~28KB

Real-time Updates
└── Every 5 seconds via useSimulatedData hook
```

---

## Integration Points (Future)

```
Backend API Integration Points
├── /api/dashboard → Hero metrics
├── /api/energy → Energy data + predictions
├── /api/water → Water zones + leaks
├── /api/policy/simulate → Policy calculations
├── /api/leaderboard → Hostel rankings
└── /api/alerts → Alert feed

WebSocket Endpoints (Real-time)
├── ws://campus/energy → Live energy updates
├── ws://campus/water → Live water flow
└── ws://campus/alerts → Push notifications

Authentication
├── /login → User authentication
├── /profile → User settings
└── /admin → Admin dashboard
```

---

## Quick Reference

| Feature | Page | Location |
|---------|------|----------|
| Hero Metrics | Dashboard | Top section |
| Energy Prediction | Dashboard, Energy | Middle section |
| Water Leak Alert | Dashboard, Water | Right panel |
| Policy Sliders | Policy | Main content |
| Hostel Rankings | Leaderboard | Table |
| Alert Filters | Alerts | Top toolbar |
| Campus Selector | All | Top-right header |
| Mobile Menu | All | Hamburger icon |

---

**🗺️ Navigation Map Complete**

Use this map to understand the complete structure and flow of the CarbonPulse AI dashboard!
