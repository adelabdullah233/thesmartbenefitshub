# SmartBenefitsHub - Local Installation Guide

## Project Overview
SmartBenefitsHub is a multi-brand SaaS ecosystem platform featuring:
- AI Tools (Content Writer, Keyword Generator, Image Generator, etc.)
- Fitness & Health (Weight Tracker, Workout Programs, Diet Plans)
- Islamic Center (Prayer Times, Worship Tracker, Quran Reading)
- Financial Education (Trading Strategies, Indicators, Bots)

## Supported Languages
- Arabic (RTL) - العربية
- English - English
- French - Français
- Spanish - Español
- German - Deutsch
- Turkish - Türkçe

## Prerequisites
- Node.js 18+ installed
- npm or pnpm package manager

## Installation Steps

### 1. Navigate to Project
```bash
cd /workspace/smartbenefitshub
```

### 2. Install Dependencies
```bash
npm install
# OR if using pnpm
pnpm install
```

### 3. Run Development Server
```bash
npm run dev
# OR
pnpm dev
```

The application will be available at: http://localhost:5173

### 4. Build for Production
```bash
npm run build
```

Build output will be in the `dist` folder.

### 5. Preview Production Build
```bash
npm run preview
# OR
pnpm preview
```

## Project Structure

```
smartbenefitshub/
├── src/
│   ├── components/
│   │   ├── Header.tsx      # Navigation header with language selector
│   │   └── Footer.tsx       # Footer with links
│   ├── pages/
│   │   ├── HomePage.tsx     # Landing page
│   │   ├── AIPage.tsx        # AI Tools page
│   │   ├── FitnessPage.tsx   # Fitness & Health page
│   │   ├── IslamicPage.tsx   # Islamic Center page
│   │   ├── FinancePage.tsx   # Financial Education page
│   │   ├── AuthPage.tsx     # Login/Register page
│   │   └── PricingPage.tsx  # Pricing plans
│   ├── lib/
│   │   └── i18n.tsx         # Internationalization system
│   ├── App.tsx              # Main app component
│   └── main.tsx             # Entry point
├── public/
├── index.html
├── package.json
├── vite.config.ts
└── tailwind.config.js
```

## Editing Content

### Changing Translations
All translations are in `src/lib/i18n.tsx`. You can modify the `translations` object to change text in any language.

### Adding New Tools
To add a new AI tool, edit `src/pages/AIPage.tsx` and add an entry to the `aiTools` array:

```tsx
{
  icon: 'icon-name',
  titleKey: 'yourTitleKey',
  descKey: 'yourDescKey',
  credits: 5,
  externalUrl: 'https://example.com',
  comingSoon: false
}
```

Then add the translations in `i18n.tsx`:
```tsx
yourTitleKey: { ar: 'العنوان', en: 'Title', ... },
yourDescKey: { ar: 'الوصف', en: 'Description', ... },
```

### Changing Dark Mode
Dark mode is controlled by the Header component. The toggle adds/removes the 'dark' class from the document element.

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

## Configuration

### Language Settings
Default language is Arabic (RTL). Change in `src/lib/i18n.tsx`:
```tsx
const [language, setLanguage] = useState<Language>(() => {
  const saved = localStorage.getItem('language');
  return (saved as Language) || 'ar';  // Change 'ar' to change default
});
```

### Adding New Languages
1. Add to `Language` type
2. Add to `languages` array with direction (ltr/rtl)
3. Add all translation keys for the new language

## Deployment

The project can be deployed to any static hosting service:
- Vercel
- Netlify
- GitHub Pages
- MiniMax Agent deployment (as configured)

Build command: `npm run build`
Output directory: `dist`

## License
All rights reserved - SmartBenefitsHub