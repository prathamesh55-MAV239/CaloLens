<div align="center">

# 🍊 CaloLens

### See what’s on your plate. Understand what’s in it.

**An AI-powered food and nutrition companion that turns a meal photo into a clearer picture of your daily nutrition.**

[![Next.js](https://img.shields.io/badge/Next.js-15.1-111111?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-149ECA?style=for-the-badge&logo=react&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-F4B740?style=for-the-badge)](LICENSE)

[Explore the code](https://github.com/prathamesh55-MAV239/CaloLens) · [Browse commit history](https://github.com/prathamesh55-MAV239/CaloLens/commits/main) · [Review data sources](SOURCES.md)

</div>

---

## ✨ A little more insight, one meal at a time

CaloLens helps make everyday nutrition easier to explore. Capture or upload a meal photo, review an AI-generated estimate, make adjustments, and keep a personal meal history—all in a warm, responsive interface.

> **The idea:** make food insights approachable, transparent, and easy to fit into the rhythm of a day.

## 🍽️ What you can do

| | Capability | How it helps |
|---|---|---|
| 📸 | **Scan a meal** | Take a photo on mobile or upload one from desktop; images are compressed client-side before analysis. |
| 🤖 | **Analyze with AI vision** | Gemini-powered image analysis identifies foods and estimates portions, calories, and macronutrients. |
| 🥗 | **Refine the result** | Rename a meal, adjust ingredient portions, add missing items, or remove items—with nutrition totals recalculated. |
| 🎯 | **Set daily goals** | Compare estimated calories with a personal target and follow protein, carbohydrate, and fat progress. |
| 🏷️ | **Organize meals** | Categorize entries as breakfast, lunch, dinner, or snack. |
| 📅 | **Look back** | Explore a date-grouped meal history, daily calorie totals, and personal meal notes. |
| 🔎 | **Ground estimates** | Cross-reference food items with USDA FoodData Central reference values. |
| 🧪 | **Try sample mode** | Explore the analysis and logging experience with offline sample data, without using API quota. |
| 📱 | **Use it anywhere** | Responsive layouts include mobile camera capture, bottom navigation, and a multi-column desktop experience. |
| 📚 | **See the sources** | An in-app source registry and [`SOURCES.md`](SOURCES.md) describe active and benchmark data sources. |

## 🧭 How it works

```mermaid
flowchart LR
    A[📷 Capture or upload] --> B[🗜️ Client-side image compression]
    B --> C[🧠 Gemini vision analysis]
    C --> D[🥑 USDA reference cross-check]
    D --> E[✏️ Review and adjust]
    E --> F[📊 Track meals and daily goals]
```

1. **Capture** a meal image or choose one from your device.
2. **Analyze** the image using the server-side meal analysis route.
3. **Review** detected foods, portions, and estimated nutritional values.
4. **Adjust** the details to better reflect what you ate.
5. **Track** meals, notes, and progress toward your daily goals.

## 🧰 Built with

- **Application:** Next.js 15, React 19, TypeScript 5.7
- **Styling:** Tailwind CSS 3.4 and a custom warm-toned design system
- **Food image analysis:** Google Gemini Vision (primary model: `gemini-2.5-flash-lite`, with configured fallbacks)
- **Nutrition reference:** USDA FoodData Central
- **Persistence:** Browser local storage for meal history and daily statistics

### A visual identity with warmth

CaloLens pairs cream and ivory surfaces with citrus-orange accents, deep-red highlights, rounded cards, and soft shadows. **Barlow Condensed** brings character to headlines and metrics; **Plus Jakarta Sans** keeps descriptions and controls clear and readable.

| Design token | Color | Use |
|---|---:|---|
| Cream | `#FFF8EC` | Main canvas |
| Warm ivory | `#FFF3DF` | Elevated surfaces |
| Warm orange | `#FF990F` | Highlights and energy accents |
| Bright orange | `#FFA82F` | Hover and gradient accents |
| Light orange | `#FFE1AC` | Borders and dividers |
| Deep burnt red | `#8D240D` | Headlines and key metrics |
| Strong red | `#B30D08` | Primary actions |
| Golden yellow | `#FFC84B` | Secondary indicators |

## 🚀 Get started

### Prerequisites

- Node.js **18 or newer** (20+ recommended)
- npm (or pnpm / yarn)
- A Google Gemini API key
- Optional: a USDA FoodData Central API key

### 1. Install

```bash
git clone https://github.com/prathamesh55-MAV239/CaloLens.git
cd CaloLens
npm install
```

### 2. Configure environment

Copy the example environment file and add your keys:

```bash
cp .env.example .env.local
```

```env
# Required: Google AI Studio — https://aistudio.google.com/app/apikey
GEMINI_API_KEY=your_gemini_api_key

# Optional: USDA FoodData Central — https://fdc.nal.usda.gov/api-key-signup.html
USDA_API_KEY=your_usda_api_key

# App URL
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

> **Keep secrets safe:** `.env.local` is gitignored. Never commit real API keys. Configure production secrets in your hosting provider’s environment settings.

### 3. Run locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to explore CaloLens. On Windows PowerShell, use `npm.cmd` if your script execution policy requires it.

### Useful checks

```bash
npm run lint
npm run build
```

## 🗂️ Project map

```text
CaloLens/
├── SOURCES.md
├── src/
│   ├── app/
│   │   ├── api/analyze-meal/route.ts  # Server-side Gemini analysis and USDA integration
│   │   ├── globals.css                # Global styles and design tokens
│   │   ├── layout.tsx                 # Root layout and metadata
│   │   └── page.tsx                   # Main application screen
│   ├── components/
│   │   ├── DailyGoalTracker.tsx       # Daily calorie and macro goals
│   │   ├── DataSourcesBadge.tsx       # Source transparency panel
│   │   ├── DisclaimerBanner.tsx       # Nutrition disclaimer
│   │   ├── ImageUploader.tsx          # Camera, upload, and sample mode
│   │   ├── MealHistory.tsx            # Meal timeline, notes, and filters
│   │   ├── MealNutritionCard.tsx      # Nutrition details and inline editing
│   │   └── Navbar.tsx                 # Responsive navigation
│   ├── lib/
│   │   ├── dataSources.ts             # Data source registry
│   │   ├── mockData.ts                # Offline sample meals
│   │   ├── storage.ts                 # Local persistence and statistics
│   │   └── usda.ts                    # FoodData Central client
│   └── types/meal.ts                  # Meal domain types
├── .env.example
├── package.json
├── tailwind.config.ts
└── README.md
```

## 🔬 Data, transparency & benchmarks

CaloLens documents its data sources and licensing notes in [`SOURCES.md`](SOURCES.md).

| Source | Purpose | Use in CaloLens |
|---|---|---|
| **Google Gemini Vision** | Food recognition and visual portion/nutrition estimation | Active analysis provider |
| **USDA FoodData Central** | Government reference nutrition values, including per-100 g data | Nutrition cross-reference |
| **Food-101** | 101-category dish recognition benchmark | Evaluation reference |
| **UECFood-256** | 256-category Japanese dish recognition benchmark | Evaluation reference |
| **Nutrition5k** | Calorie and macronutrient estimation benchmark | Evaluation reference |
| **Open Food Facts** | Packaged-food label and OCR experiments | Evaluation reference |
| **January/food-vision-v1** | Baseline food vision model | Benchmark comparison |
| **AI4Food-NutritionDB, OmniFood8K, FooDD** | Future evaluation references | On hold |

Refer to [`SOURCES.md`](SOURCES.md) for licensing, attribution, and usage details before using these datasets or sources.

## 🛣️ Development workflow

The project uses a small-iteration workflow:

```text
Make a change → Test locally → Open a pull request → Preview → Merge → Smoke-check
```

For contributions, create a focused feature branch, run the lint and production build checks, and verify key flows after deployment: image upload, analysis, editing, and meal history.

## 📜 Updates & commit history

CaloLens evolves through its Git history. [Browse every commit](https://github.com/prathamesh55-MAV239/CaloLens/commits/main) for the authoritative, up-to-date record of changes and releases. This keeps the README from duplicating or going stale beside the actual commit log.

## ⚠️ Nutrition & medical disclaimer

CaloLens provides **visual estimates**, not laboratory measurements. Image analysis cannot reliably determine exact cooking oils, hidden sodium, brand-specific recipes, or the precise density and weight of a portion. Actual nutrition may differ.

**CaloLens is not medical advice.** Do not use it for clinical treatment, medical dietary planning, or management of a medical condition. Consult a qualified health professional for advice tailored to your needs.

## 📄 License

Distributed under the [MIT License](LICENSE).

---

<div align="center">

**Made for more mindful meals.** 🍊

[⬆ Back to top](#-calolens)

</div>
