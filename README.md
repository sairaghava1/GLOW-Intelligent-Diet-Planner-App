# 🌿 GLOW – Intelligent Diet Planner App

A fully functional AI-powered diet planner web app that generates personalised meal plans based on BMI, lifestyle, and dietary preferences. Built with HTML, CSS, and JavaScript. Live demo available via GitHub Pages.

---

## 🌐 Live Demo

👉 **[Try GLOW Live](https://YOUR_USERNAME.github.io/glow-diet-planner)**

---

## 📊 Project Overview

GLOW is a client-side web application that walks users through a 3-step input form, calculates their BMI and TDEE (Total Daily Energy Expenditure) using the Mifflin-St Jeor equation, and generates a fully personalised daily meal plan with macro breakdowns.

**Features:**
- BMI calculation with real-time feedback
- TDEE calculation based on activity level
- Calorie targets adjusted for goal (lose weight / build muscle / maintain)
- Macro split (protein, carbs, fat) calculated per goal and diet type
- Full day meal plan: Breakfast, Lunch, Snack, Dinner
- Per-food macro pills (protein / carbs / fat)
- Personalised nutrition tips per goal
- Supports: No Restriction, Vegetarian, Vegan, Keto, High Protein
- Allergy/avoidance tags: Nuts, Dairy, Gluten, Fish, Eggs
- Fully responsive — works on mobile and desktop

---

## 📁 Project Structure

```
glow/
│
├── index.html     # Complete app (HTML + CSS + JS in one file)
└── README.md
```

---

## 🧮 Science Behind the App

### BMI Calculation
```
BMI = weight(kg) / height(m)²
```

### TDEE – Mifflin-St Jeor Equation
```
Male BMR   = 10×weight + 6.25×height − 5×age + 5
Female BMR = 10×weight + 6.25×height − 5×age − 161

TDEE = BMR × Activity Multiplier
  Sedentary    → ×1.2
  Light        → ×1.375
  Moderate     → ×1.55
  Very Active  → ×1.725
  Athlete      → ×1.9
```

### Calorie Targets by Goal
| Goal | Adjustment |
|---|---|
| Lose Weight | TDEE − 400 kcal |
| Build Muscle | TDEE + 300 kcal |
| Maintain | TDEE |
| Keto | Max 1,800 kcal |

### Macro Split
| Diet/Goal | Protein | Carbs | Fat |
|---|---|---|---|
| Default | 25% | 45% | 30% |
| Muscle / High Protein | 35% | 35% | 30% |
| Keto | 25% | 10% | 65% |

---

## 🚀 How to Run

### Option 1 – Open Directly
Just open `index.html` in any web browser. No server, no dependencies.

### Option 2 – Host on GitHub Pages
1. Create a new GitHub repo named `glow-diet-planner`
2. Upload `index.html`
3. Go to Settings → Pages → Deploy from main branch
4. Your live link: `https://YOUR_USERNAME.github.io/glow-diet-planner`

---

## 🛠️ Technologies Used

| Category | Details |
|---|---|
| Structure | HTML5 |
| Styling | CSS3 (custom, no frameworks) |
| Logic | Vanilla JavaScript |
| Design | Figma (UI prototype) |
| Hosting | GitHub Pages |

---

## 📸 Screenshots

*(Add screenshots of the Home, Form, and Results screens after opening in browser)*

---

## 👤 Author

**Kanakamedala Dhruvasai**
📧 sairaghava2005@gmail.com | 📍 Hyderabad, India
