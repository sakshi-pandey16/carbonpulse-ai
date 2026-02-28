# CarbonPulse AI – Campus Carbon Intelligence System

## 🎯 Complete Implementation Summary

A professional, startup-grade SaaS dashboard built with React, Tailwind CSS, Recharts, and Framer Motion. This is a fully functional, investor-ready demo for climate-tech presentations.

---

## 🛠 Tech Stack

- **Framework**: React (Vite)
- **Styling**: Tailwind CSS v4 with Dark Theme (#0a0a0a)
- **Charts**: Recharts (animated data visualizations)
- **Icons**: Lucide-React
- **Animations**: Motion (Framer Motion)
- **Design**: Glassmorphism with backdrop-blur-md

---

## 🎨 Design System

### Color Palette
- **Background**: Deep Charcoal/Black (#0a0a0a)
- **Accents**:
  - Emerald Green (#10b981) - Positive metrics & savings
  - Amber (#f59e0b) - Warnings & solar data
  - Rose (#f43f5e) - Alerts & critical issues
  - Purple (#a855f7) - AI predictions
  - Blue (#3b82f6) - Real-time data

### Effects
- **Glassmorphism**: `bg-white/5 backdrop-blur-md border border-white/10`
- **Shadows**: `shadow-2xl` with color-specific glows
- **Animations**: Entry transitions, hover effects, animated counters

---

## 🚀 Core Features Implemented

### 1. **Top Navigation Bar**
- **Logo**: CarbonPulse AI with emerald gradient
- **Live Status**: Pulsing green dot with "System Active"
- **Campus Selector**: Dropdown for multiple campuses (IIT Bombay, Delhi, Madras)
- **Admin Button**: User profile access

### 2. **AI Feature Badges**
Three prominent badges displaying:
- 🧠 AI Anomaly Detection Active
- 📊 Predictive Load Forecasting Enabled
- ✨ Behavioral Nudging Engine Running

### 3. **Hero Metrics - "The Pulse Row"**
Four large animated KPI cards with:
- ⚡ Total Energy Consumption (kWh)
- 💧 Total Water Usage (Liters)
- 🌍 CO₂ Emitted Today (calculated: `Energy × 0.82 kg CO₂/kWh`)
- 💰 Estimated Cost Saved (₹)

**Features**:
- Animated counter effects (counts up on load)
- Trend indicators (↑/↓ percentage)
- Color-coded glassmorphism cards
- Hover scale animations

### 4. **CO₂ Savings Highlight**
Prominent banner showing:
- **Today Campus Saved**: X kg CO₂
- **Trees Equivalent**: Calculated as `CO₂ saved / 0.06 kg per day`
- **Net Zero Progress**: 64% towards 2070 goal

### 5. **Predictive Energy Panel** 🔥
The centerpiece - Real-time vs AI-predicted load with:

**Linear Regression Implementation**:
```typescript
y = mx + b
slope (m) = (n·ΣXY - ΣX·ΣY) / (n·ΣX² - (ΣX)²)
intercept (b) = (ΣY - m·ΣX) / n
```

**Features**:
- 24-hour energy usage chart
- **AI Predictions**: Linear regression for next 4 hours
- **Anomaly Detection**: Red alert if current load > predicted mean by 15%
- Anomaly threshold reference line
- Dual-area chart (actual vs predicted)
- Real-time statistics: Current Load, Average, Peak Today
- Alert banners with detailed anomaly info

### 6. **Water Leak Detection Panel**
AI-powered flow rate analysis:
- Line chart showing water flow over 12 hours
- **Leak Probability Score**: 0-100% with progress bar
- **Status Badges**: Normal (green) / Warning (amber) / Critical (red)
- **Alerts**: "Possible Leak Detected in Hostel Block B - Floor 2"
- Current flow rate display

### 7. **Enhanced Policy Simulator** - "What-If" Center
Interactive controls with **instant calculations**:

**Input Controls**:
1. **AC Runtime Reduction**: Slider (0-100%)
   - AC represents 35% of total energy
2. **Solar Grid Offset**: Slider (0-100%)
   - Direct solar contribution
3. **No-Vehicle Day**: Toggle switch
   - Adds 480 kWh/month savings

**Output Dashboard** (Updates in Real-Time):
- 📉 Energy Saved (kWh/month)
- 🍃 CO₂ Reduced (kg/month)
- 💰 Money Saved (₹/month)
- 🌳 **Trees Planted Equivalent**

**Math**:
```
Total Savings = (Base × 0.35 × AC%) + (Base × Solar%) + Vehicle Savings
CO₂ = Savings × 0.82
Money = Savings × ₹8.5/kWh
Trees = CO₂ / 0.06 kg/day
```

### 8. **Gamified Hostel Leaderboard**
Competition-driven rankings:

**Columns**:
1. **Rank**: #1-5 with trophy/medal icons
2. **Hostel Name**: Color-coded (green for top 3)
3. **Energy/Student**: kWh per capita
4. **Water/Capita**: Liters usage
5. **Leakage Score**: 0-100 (lower is better, color-coded)
6. **CO₂ Saved**: kg emissions prevented
7. **Green Rank**: Gold/Silver/Bronze badges

**Features**:
- Top 3 highlighted with emerald background
- Trophy icons: 🏆 Gold, 🥈 Silver, 🥉 Bronze
- Hover effects on rows
- Bottom stats showing top performers' efficiency

### 9. **Smart Alert Center**
Scrollable notification panel with:

**6 Color-Coded Alert Types**:
- ⚠️ Warning (amber): "Lab 3 AC left ON for 2 hours"
- ✅ Success (green): "Hostel C performing 18% better"
- 🔴 Error (rose): "Water flow irregularity detected"
- ℹ️ Info (blue): "Solar panel efficiency at 94%"

**Features**:
- Custom scrollbar styling
- Timestamps (5m ago, 1h ago, etc.)
- Icon indicators for each alert type
- Hover scale animations

### 10. **Scalability Section**
System-wide infrastructure metrics:

**Three Key Metrics**:
1. **Buildings Connected**: 24 (+3 this month)
2. **Sensors Active**: 486 (98.7% uptime)
3. **Annual Savings**: ₹12.4L vs last year

**Net Zero Progress Bar**:
- Animated progress: 67% towards 2070
- Gradient purple-to-pink fill
- "On track to achieve carbon neutrality by 2070"

---

## 📊 Data Logic & Simulation

### **useSimulatedData Hook**
Custom React hook that:
- Updates data every **5 seconds**
- Simulates realistic energy fluctuations
- Detects anomalies (spike > 15% above normal)
- Returns: energy, water, CO₂, costs, leak probability, net zero progress

```typescript
interface DashboardData {
  energy_kwh: number;
  water_liters: number;
  co2_today: number;
  cost_saved: number;
  anomaly_detected: boolean;
  leak_probability: number;
  net_zero_progress: number;
  solar_generation: number;
}
```

### **Linear Regression Engine**
```typescript
calculateLinearRegression(data: {x: number, y: number}[])
```
Returns slope and intercept for predictive trendline.

### **Energy Pattern Generation**
Realistic 24-hour patterns:
- Morning peak: 6-9 AM (1100 kWh)
- Lunch peak: 12-2 PM (1300 kWh)
- Evening peak: 6-10 PM (1500 kWh)
- Night low: 10 PM-6 AM (600 kWh)

---

## 🎨 Component Architecture

### `/src/app/App.tsx`
Main dashboard orchestrator

### `/src/app/components/`
- `MetricCard.tsx` - Animated KPI cards
- `PredictiveEnergyPanel.tsx` - Linear regression chart
- `WaterLeakPanel.tsx` - Leak detection with flow chart
- `EnhancedPolicySimulator.tsx` - Interactive what-if controls
- `EnhancedLeaderboard.tsx` - Gamified hostel rankings
- `AlertCenter.tsx` - Smart notification panel
- `ScalabilitySection.tsx` - Infrastructure metrics

### `/src/app/hooks/`
- `useSimulatedData.ts` - Real-time data simulation
- Linear regression calculations
- Trees equivalent calculator

---

## 🎯 Key Formulas & Calculations

### 1. **CO₂ Emissions**
```
CO₂ (kg) = Energy (kWh) × 0.82 (India emission factor)
```

### 2. **Trees Planted Equivalent**
```
Trees = CO₂ saved (kg) / 0.06 kg per day
Average tree absorbs ~22 kg CO₂/year = 0.06 kg/day
```

### 3. **Linear Regression (Prediction)**
```
y = mx + b
m = (n·ΣXY - ΣX·ΣY) / (n·ΣX² - (ΣX)²)
b = (ΣY - m·ΣX) / n
```

### 4. **Anomaly Detection**
```
Anomaly Threshold = Average Energy × 1.15
If Current > Threshold → Alert
```

### 5. **Policy Savings**
```
AC Savings = Base Energy × 35% × Reduction%
Solar Savings = Base Energy × Solar%
Vehicle Savings = 480 kWh/month (if enabled)
Total = AC + Solar + Vehicle
```

---

## 📱 Responsive Design

- **Desktop**: Full 4-column grid layouts
- **Tablet**: 2-column adaptive grids
- **Mobile**: Single column stack
- All charts use `ResponsiveContainer`
- Navigation collapses appropriately

---

## ✨ Animations & Effects

### Entry Animations
- Staggered delays (0.1s increments)
- Fade-in + slide-up transitions
- Scale animations on mount

### Interactive Effects
- Hover scale (1.05x) on cards
- Button hover states
- Pulsing live indicators
- Smooth slider interactions

### Counter Animations
Metric cards count from 0 to target value over 2 seconds using:
```typescript
setInterval(() => {
  start += increment;
  if (start >= end) clearInterval();
}, 16ms);
```

---

## 💼 Startup-Ready Features

### Footer
```
"AI Infrastructure for Sustainable Campuses – Built for Net Zero India 2070"
"Subscription Model – ₹15,000 per Campus / Year"
```

### Branding Elements
- Professional emerald green brand color
- Modern sans-serif typography
- Clean, minimal, uncluttered layout
- SaaS-grade UI components

### Investor Demo Ready
- Real-time data simulation
- AI/ML feature labels prominently displayed
- Gamification for engagement
- Clear ROI metrics (cost savings, CO₂ reduction)
- Scalability indicators

---

## 🎓 Educational Value

### For Students/Developers
- Advanced React patterns (custom hooks)
- Complex state management
- Mathematical algorithms (linear regression)
- Responsive design best practices
- Animation orchestration
- Data visualization with Recharts

### For Climate Tech
- Carbon accounting formulas
- IoT sensor integration patterns
- Behavioral nudging concepts
- Sustainability metrics visualization
- Net Zero progress tracking

---

## 🔧 Installation & Setup

```bash
# Already installed packages:
- recharts
- lucide-react
- motion (Framer Motion)
- tailwindcss v4

# No additional installations needed
```

---

## 🎉 Hackathon Presentation Tips

1. **Start with the Hero Metrics** - Show live counter animations
2. **Demonstrate Policy Simulator** - Move sliders, show instant updates
3. **Highlight AI Predictions** - Point out linear regression trendline
4. **Show Anomaly Detection** - Explain the 15% threshold logic
5. **Present Leaderboard** - Gamification hook for engagement
6. **End with Footer** - Business model & Net Zero alignment

---

## 📈 Future Enhancement Ideas

- [ ] Multi-campus comparison view
- [ ] Real backend API integration
- [ ] User authentication & roles
- [ ] Historical trend analysis (7/30/90 days)
- [ ] Mobile app version
- [ ] Export reports (PDF/Excel)
- [ ] Custom alert rules configuration
- [ ] Integration with actual IoT sensors

---

## 🏆 Project Highlights

✅ **Linear regression** implementation for predictions  
✅ **Real-time data simulation** every 5 seconds  
✅ **Anomaly detection** with 15% threshold  
✅ **Interactive policy simulator** with instant feedback  
✅ **Gamified leaderboard** with rankings & badges  
✅ **Glassmorphism design** with backdrop blur  
✅ **Responsive layout** for all devices  
✅ **Professional animations** with Motion  
✅ **Complete calculations**: CO₂, costs, trees equivalent  
✅ **Startup-ready** investor demo quality  

---

**Built with ❤️ for Climate Action & Net Zero India 2070**
