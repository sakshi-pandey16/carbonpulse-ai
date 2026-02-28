# 🚀 CarbonPulse AI - Quick Start Guide

## Welcome to CarbonPulse AI Dashboard!

This is a professional, multi-page sustainability dashboard with AI-powered analytics, real-time monitoring, and interactive policy simulation.

---

## 📋 Prerequisites

- Node.js installed
- npm or pnpm package manager
- Modern web browser

---

## 🏃 Getting Started

### 1. Navigate to the Project
```bash
cd /path/to/carbonpulse-ai
```

### 2. Install Dependencies (if not already installed)
```bash
npm install
# or
pnpm install
```

### 3. Start Development Server
```bash
npm run dev
# or
pnpm dev
```

### 4. Open in Browser
```
http://localhost:5173
```

---

## 🗺️ Navigation Guide

### Main Pages

| Page | URL | Description |
|------|-----|-------------|
| **Dashboard** | `/` | Overview with hero metrics |
| **Energy Analytics** | `/energy` | Detailed energy monitoring |
| **Water Management** | `/water` | Water leak detection |
| **Policy Simulator** | `/policy` | What-if scenario planning |
| **Leaderboard** | `/leaderboard` | Hostel rankings |
| **Alerts** | `/alerts` | Alert management center |

---

## 🎯 Key Features to Explore

### 1️⃣ Dashboard Page
- View 4 animated hero metrics (Energy, Water, CO₂, Cost)
- Check CO₂ savings highlight
- Monitor real-time energy predictions
- Detect water leaks

### 2️⃣ Energy Analytics
- See building-wise energy distribution
- Check peak demand times
- Monitor solar generation
- View AI predictions with linear regression

### 3️⃣ Water Management
- Monitor 6 zones for water consumption
- Check leak risk assessment
- Get conservation recommendations
- View system health metrics

### 4️⃣ Policy Simulator
- **Try this first!** Most interactive page
- Move AC Reduction slider (0-100%)
- Move Solar Offset slider (0-100%)
- Toggle No-Vehicle Day
- Watch instant savings calculations

### 5️⃣ Leaderboard
- View gamified hostel rankings
- Check top 3 performers (Gold/Silver/Bronze)
- See performance insights
- Track monthly challenge progress

### 6️⃣ Alerts
- Filter alerts by type
- View statistics dashboard
- Configure notification preferences
- See alert analytics

---

## 🏫 Campus Selection

**Top-right dropdown:**
- Main Campus
- North Campus
- South Campus
- Central Campus

Select a campus to view its specific data (simulated).

---

## 📱 Mobile Experience

### Desktop
- Horizontal navigation tabs below header
- Full feature set
- Multi-column layouts

### Mobile
1. Tap **hamburger icon** (☰) in top-right
2. Slide-down menu appears
3. Select page
4. Menu auto-closes

---

## 🎨 UI Elements Explained

### Glassmorphism Cards
Semi-transparent cards with backdrop blur effect:
- **White/5%** background
- **Blur medium** effect
- **Subtle borders**

### Color Coding
- 🟢 **Emerald** - Positive metrics, savings
- 🟡 **Amber** - Warnings, solar data
- 🔴 **Rose** - Critical alerts
- 🟣 **Purple** - AI predictions
- 🔵 **Blue** - Real-time data

### Icons
- ⚡ Energy
- 💧 Water
- 🌿 CO₂ / Sustainability
- ₹ Cost / Money
- 🏆 Rankings / Awards
- 🔔 Alerts

---

## 🧮 Key Calculations

### CO₂ Emissions
```
CO₂ (kg) = Energy (kWh) × 0.82
```
*India's average emission factor*

### Trees Equivalent
```
Trees = CO₂ saved ÷ 0.06 kg/day
```
*Average tree absorbs ~22 kg CO₂/year*

### Policy Savings (Monthly)
```
AC Savings = Base × 35% × Reduction%
Solar Savings = Base × Solar%
Vehicle Savings = 480 kWh (if enabled)
Total = AC + Solar + Vehicle
```

---

## 🤖 AI Features

### 1. Anomaly Detection
- Monitors energy consumption
- Alerts if current > average × 1.15
- Red badge appears on Energy Analytics

### 2. Predictive Forecasting
- Uses linear regression (y = mx + b)
- Predicts next 4 hours of energy load
- Purple dashed line on charts

### 3. Behavioral Nudging
- Badge shows "Engine Running"
- Affects policy recommendations

---

## 🎮 Interactive Elements

### Try These!

1. **Policy Simulator Sliders**
   - Navigate to `/policy`
   - Move AC slider to 50%
   - Move Solar slider to 30%
   - Toggle No-Vehicle Day ON
   - See instant results

2. **Campus Selector**
   - Change from Main to North Campus
   - Notice data updates (simulated)

3. **Alert Filters**
   - Go to `/alerts`
   - Click "Critical" filter
   - See only critical alerts

4. **Mobile Menu**
   - Resize browser to mobile width
   - Click hamburger icon
   - Navigate between pages

---

## 📊 Data Simulation

### Real-Time Updates
- Data refreshes **every 5 seconds**
- Energy values fluctuate realistically
- Anomalies detected automatically

### Simulated Patterns

**Energy (24-hour cycle):**
- Night (12AM-6AM): ~600 kWh
- Morning (6AM-9AM): ~1100 kWh
- Midday (12PM-2PM): ~1300 kWh
- Evening (6PM-10PM): ~1500 kWh (peak)

**Water:**
- Gradual increase throughout day
- Leak spike after 4PM (simulated)

---

## 🏆 Gamification System

### Leaderboard Rankings

**Criteria:**
1. Energy per student (lower is better)
2. Water per capita (lower is better)
3. Leakage score (0-100, lower is better)
4. CO₂ saved (higher is better)

**Badges:**
- 🥇 **Gold** - Top performer
- 🥈 **Silver** - Second place
- 🥉 **Bronze** - Third place

**Rewards:**
- Extended recreational hours
- Green fund allocations (₹1,500-₹5,000)
- Recognition & certificates

---

## 🎯 Demo Scenarios

### Scenario 1: Energy Crisis
1. Go to Dashboard
2. Notice "Anomaly Detected" alert
3. Go to Energy Analytics
4. Check Peak Demand card
5. See 14% above average warning

### Scenario 2: Water Leak
1. Go to Water Management
2. Check Leak Probability: 72%
3. See "Possible Leak in Block B" alert
4. View flow rate chart spike

### Scenario 3: Policy Planning
1. Go to Policy Simulator
2. Set AC Reduction to 40%
3. Set Solar Offset to 35%
4. Enable No-Vehicle Day
5. See monthly savings: ~7,200 kWh, 5,904 kg CO₂

### Scenario 4: Competition
1. Go to Leaderboard
2. Check top 3 hostels
3. View "March Challenge" progress
4. See Hostel A & C achieved target

---

## 💡 Tips & Tricks

### Best Experience
- Use **Chrome, Firefox, or Safari**
- Screen width: **1280px+** for desktop
- Enable JavaScript
- Clear cache if issues occur

### Performance
- Real-time updates may pause on inactive tabs
- Refresh page to reset simulated data
- Charts render smoothly on modern devices

### Navigation
- Click **logo** to return to Dashboard
- Use **browser back** button
- Bookmark specific pages

---

## 🐛 Troubleshooting

### Issue: Page Not Loading
**Solution:** Refresh browser (Ctrl+R / Cmd+R)

### Issue: Data Not Updating
**Solution:** Check console for errors, refresh page

### Issue: Mobile Menu Won't Close
**Solution:** Click outside menu or navigate to a page

### Issue: Charts Not Rendering
**Solution:** Ensure browser supports SVG, try different browser

---

## 📈 Understanding the Data

### Hero Metrics (Dashboard)

| Metric | Typical Range | Good Performance |
|--------|---------------|------------------|
| Energy | 800-1800 kWh | <1200 kWh |
| Water | 40,000-60,000 L | <50,000 L |
| CO₂ | 650-1500 kg | <1000 kg |
| Cost Saved | ₹15,000-25,000 | >₹20,000 |

### Leaderboard Scores

| Rank | Energy/Student | Leakage Score | Performance |
|------|----------------|---------------|-------------|
| Gold | <15 kWh | <15 | Excellent |
| Silver | 15-17 kWh | 15-20 | Good |
| Bronze | 17-19 kWh | 20-30 | Fair |
| Standard | >19 kWh | >30 | Needs Improvement |

---

## 🎨 Customization Guide

### Change Campus Name
```typescript
// In Layout.tsx, line 37
const [selectedCampus, setSelectedCampus] = useState('Your Campus');
```

### Modify Update Interval
```typescript
// In useSimulatedData.ts, line 29
setInterval(() => {
  // Your update logic
}, 3000); // Change 5000 to 3000 for 3 seconds
```

### Add New Page
1. Create `NewPage.tsx` in `/src/app/pages/`
2. Add route in `/src/app/routes.tsx`
3. Add nav item in `/src/app/components/Layout.tsx`

---

## 📚 Additional Resources

- `/DASHBOARD_DOCUMENTATION.md` - Complete feature guide
- `/TAILWIND_SETUP.md` - Design system reference
- `/MULTI_PAGE_DASHBOARD_GUIDE.md` - Architecture details
- `/CHANGELOG.md` - Recent changes

---

## 🎉 Ready to Explore!

**Start Here:**
1. ✅ Dashboard page - Get overview
2. ✅ Policy Simulator - Try sliders
3. ✅ Leaderboard - Check rankings
4. ✅ Energy Analytics - View predictions
5. ✅ Water Management - Find leaks
6. ✅ Alerts - Manage notifications

---

## 💬 Need Help?

### Common Questions

**Q: How do I reset the data?**
A: Refresh the browser page (F5 or Cmd+R)

**Q: Can I change the campus selector options?**
A: Yes, edit `/src/app/components/Layout.tsx` lines 79-82

**Q: How do I add more hostels to leaderboard?**
A: Edit `/src/app/components/EnhancedLeaderboard.tsx` hostelData array

**Q: Is this connected to a real backend?**
A: No, it uses simulated data. Perfect for demos!

---

## 🚀 Next Steps

### For Presentation
1. Start at Dashboard
2. Show real-time updates
3. Demo Policy Simulator
4. Present Leaderboard gamification
5. Highlight AI predictions

### For Development
1. Review code structure
2. Understand React Router setup
3. Study data simulation hook
4. Explore component architecture

### For Deployment
1. Run `npm run build`
2. Deploy `/dist` folder
3. Configure server for SPA routing
4. Set environment variables

---

## 🌟 Features at a Glance

✅ 6 dedicated pages  
✅ Real-time data simulation  
✅ AI anomaly detection  
✅ Linear regression predictions  
✅ Interactive policy simulator  
✅ Gamified leaderboard  
✅ Smart alert center  
✅ Responsive design  
✅ Glassmorphism UI  
✅ Campus selector  

---

**🎯 Built for Net Zero India 2070**

**Enjoy exploring CarbonPulse AI!** 🌱

---

*Last Updated: February 28, 2026*  
*Version: 2.0.0*
