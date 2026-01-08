# Family Trip Planner

A modern, family-friendly trip planning application built with **Vite** and **Tailwind CSS**.

## Features

- 👨‍👩‍👧‍👦 Family-First Planning - Tailored for all age groups
- 🍛 Food Preferences - Indian cuisine and dietary options
- 💰 Smart Budget Planning - Realistic cost estimates
- 🏥 Safety & Comfort - Medical facilities and accessibility
- 🎯 Custom Itineraries - Day-by-day personalized plans
- ♿ Accessibility Options - Special considerations for elders

## Tech Stack

- **Vite** - Fast build tool and dev server
- **Tailwind CSS** - Utility-first CSS framework
- **Vanilla JavaScript** - No framework dependencies
- **PostCSS** - CSS processing with Autoprefixer

## Getting Started

### Installation

```bash
npm install
```

### Development

```bash
npm run dev
```

Open your browser and navigate to `http://localhost:3000`

### Build for Production

```bash
npm run build
```

### Preview Production Build

```bash
npm run preview
```

## Project Structure

```
trip planner/
├── src/
│   ├── main.js       # Main application logic
│   └── style.css     # Tailwind CSS and custom styles
├── index.html        # Main HTML file
├── package.json      # Dependencies and scripts
├── tailwind.config.js # Tailwind configuration
├── postcss.config.js # PostCSS configuration
├── vite.config.js    # Vite configuration
└── README.md         # This file
```

## Features Overview

### Multi-Step Form
- Step 1: Family Details (adults, children, elders, special requirements)
- Step 2: Trip Preferences (type, region, food, climate)
- Step 3: Budget & Dates (budget range, accommodation, transportation)

### Personalized Results
- Destination recommendations based on preferences
- Detailed budget breakdown
- Sample itinerary
- Family-specific travel tips

### Popular Destinations
- Goa, Manali, Kerala, Jaipur
- Andaman, Shimla, Udaipur, Rishikesh
- And many more family-friendly locations

## Customization

### Tailwind Colors

The primary brand color can be customized in `tailwind.config.js`:

```javascript
colors: {
  primary: {
    DEFAULT: '#FF385C',
    dark: '#E31C5F',
  },
}
```

### Adding New Destinations

Edit the `destinations` array in `src/main.js` to add new locations.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

This project is for educational and personal use.

---

Made with ❤️ for Indian Families
