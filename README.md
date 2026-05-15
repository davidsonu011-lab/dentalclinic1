# Welcome to Your Miaoda Project
Miaoda Application Link URL
    URL:https://medo.dev/projects/app-acfiyay38w75

# Premium Dental Clinic Website

A high-end, luxury dental clinic website featuring modern UI, smooth animations, and premium medical branding. Built with React, TypeScript, Tailwind CSS, and shadcn/ui components.

## ✨ Features

### 🎨 Design & UI
- **Premium Color Palette**: Deep Blue, Teal, and Soft Gold with luxury medical aesthetic
- **Glassmorphism Effects**: Modern frosted glass design elements
- **Dark Mode Support**: Seamless theme switching with persistent preferences
- **Fully Responsive**: Optimized for desktop, tablet, and mobile devices
- **Smooth Animations**: Fade, slide, and scale effects using Motion library

### 🏥 Core Sections

#### Hero Section
- Full-screen hero with high-quality patient imagery
- Dual CTAs: Book Appointment & Call Now
- Trust indicators with star ratings and patient count
- Animated statistics showcase

#### About Doctor
- Professional doctor profile with credentials
- Animated statistics counters
- Years of experience and patient testimonials
- Inspirational quote section

#### Services
- 6 Interactive service cards with hover effects
- Modal dialogs with detailed treatment information
- Service categories:
  - Dental Implants
  - Cosmetic Dentistry
  - Orthodontics
  - Oral Surgery
  - Endodontics
  - General Care

#### Smile Gallery
- Custom Before/After image slider component
- Interactive drag-to-compare functionality
- Showcase of real treatment transformations
- Case descriptions and treatment details

#### Testimonials
- Auto-sliding carousel with Embla Carousel
- 5-star ratings display
- Professional patient portraits
- Role and company information

#### Why Choose Us
- Icon-based benefits grid
- Modern equipment highlights
- Painless treatment guarantees
- Sterilization and safety protocols

#### Appointment Booking
- Interactive form with validation (React Hook Form + Zod)
- Date picker with calendar component
- Service selection dropdown
- WhatsApp integration for instant confirmation
- Success state with redirect

#### Contact Section
- Embedded Google Maps
- Clinic operating hours
- Click-to-call functionality
- Email and address information
- Social media links

### 🚀 Additional Features
- **WhatsApp Floating Button**: Persistent chat button with tooltip
- **Scroll to Top**: Smooth scroll button appears after scrolling
- **Loading Screen**: Branded loading animation on initial page load
- **SEO Optimized**: Comprehensive meta tags for search engines
- **Admin Panel**: Mock dashboard for content management simulation

## 🛠️ Technology Stack

- **Framework**: React 18 with TypeScript
- **Styling**: Tailwind CSS with custom design tokens
- **UI Components**: shadcn/ui (Radix UI primitives)
- **Animations**: Motion (Framer Motion)
- **Forms**: React Hook Form with Zod validation
- **Routing**: React Router v7
- **Icons**: Lucide React
- **Build Tool**: Vite
- **Theme**: next-themes for dark mode

## 📁 Project Structure

```
src/
├── components/
│   ├── ui/              # shadcn/ui components
│   ├── Navbar.tsx       # Navigation with dark mode toggle
│   ├── Hero.tsx         # Hero section
│   ├── About.tsx        # About doctor section
│   ├── Services.tsx     # Services with modals
│   ├── Gallery.tsx      # Before/After slider
│   ├── Testimonials.tsx # Testimonial carousel
│   ├── WhyChooseUs.tsx  # Benefits section
│   ├── Booking.tsx      # Appointment form
│   ├── Contact.tsx      # Contact with map
│   ├── Footer.tsx       # Footer section
│   ├── WhatsAppButton.tsx   # Floating WhatsApp button
│   ├── ScrollToTop.tsx      # Scroll to top button
│   └── LoadingScreen.tsx    # Loading animation
├── pages/
│   ├── Home.tsx         # Main landing page
│   └── Admin.tsx        # Admin dashboard
├── routes.tsx           # Route configuration
├── App.tsx              # Main app component
└── index.css            # Global styles & design tokens
```

## 🎨 Design System

### Color Palette
- **Primary**: Deep Blue (HSL: 217, 33%, 17%)
- **Secondary**: Teal (HSL: 173, 80%, 40%)
- **Accent**: Soft Gold (HSL: 45, 60%, 55%)
- **Background**: Light Gray (HSL: 210, 40%, 98%)
- **Foreground**: Dark Blue (HSL: 222, 84%, 5%)

### Typography
- Clean, modern sans-serif font stack
- Responsive font sizes with Tailwind utilities
- Bold headings with gradient text effects

### Spacing & Layout
- Consistent padding and margin scale
- Container max-width: 1280px (7xl)
- Section padding: 96px vertical (py-24)

## 🚀 Getting Started

### Prerequisites
- Node.js 18+ 
- pnpm (recommended) or npm

### Installation

```bash
# Install dependencies
pnpm install

# Run linting (builds and checks code)
npm run lint
```

### Development
The application is designed to be deployed directly. Use `npm run lint` to validate the code.

## 📱 Responsive Design

- **Desktop**: Full-width layouts with multi-column grids
- **Tablet**: Adjusted layouts with 2-column grids
- **Mobile**: Single-column stacked layouts with drawer navigation

## ♿ Accessibility

- Semantic HTML5 elements
- ARIA labels and roles
- Keyboard navigation support
- Focus indicators on interactive elements
- High contrast color ratios (WCAG AA compliant)

## 🔧 Customization

### Changing Colors
Edit `src/index.css` to modify the design tokens:

```css
:root {
  --primary: 217 33% 17%;
  --secondary: 173 80% 40%;
  --accent: 45 60% 55%;
  /* ... */
}
```

### Adding New Sections
1. Create component in `src/components/`
2. Import and add to `src/pages/Home.tsx`
3. Update navigation links in `src/components/Navbar.tsx`

### Modifying Services
Edit the `services` array in `src/components/Services.tsx`:

```typescript
const services = [
  {
    title: 'Your Service',
    description: 'Short description',
    fullDescription: 'Detailed description',
    icon: <YourIcon />,
    image: 'image-url'
  }
];
```

## 📞 WhatsApp Integration

The WhatsApp button and booking form use the following format:

```typescript
const whatsappUrl = `https://wa.me/1234567890?text=${encodeURIComponent(message)}`;
```

**To customize**: Replace `1234567890` with your actual WhatsApp number (with country code, no + or spaces).

## 🗺️ Google Maps Integration

The embedded map uses Google Maps Embed API. To customize the location:

1. Open `src/components/Contact.tsx`
2. Modify the `src` attribute in the iframe:

```html
src="https://www.google.com/maps/embed/v1/place?key=YOUR_API_KEY&q=Your+Location"
```

## 📊 Admin Panel

Access the admin panel at `/admin` route. Features include:
- Dashboard with statistics
- Today's appointment schedule
- Patient management interface
- Gallery management
- Clinical alerts

## 🎯 Performance Optimizations

- Lazy loading for images
- Code splitting with React.lazy
- Optimized animations with Motion
- Minimal bundle size with tree-shaking
- Efficient re-renders with React.memo

## 📄 License

© 2026 Premium Dental Clinic. All rights reserved.

## 🤝 Support

For questions or support, contact:
- Email: concierge@premiumdental.com
- Phone: +1 (234) 567-890
- WhatsApp: Click the floating button on the website

---

**Built with ❤️ for exceptional dental care experiences**
