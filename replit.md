# Minimalist Skin Analysis App

## Overview

This is a mobile-first web application for AI-powered skin analysis and personalized skincare recommendations. The app provides a guided consultation process through multiple screens, culminating in product recommendations based on user responses and photo analysis.

## User Preferences

Preferred communication style: Simple, everyday language.

## Recent Changes (January 22, 2025)

✓ Removed language selection and location permission pages from user flow
✓ Enhanced camera functionality to actually capture photos from device camera  
✓ Added skin analysis display component matching provided reference design
✓ Implemented functional shopping cart with add/remove items and quantity management
✓ Created complete checkout system with order processing and confirmation
✓ Added scrolling capability to skin concerns page for better mobile experience
✓ Enhanced chat consultation with proper welcome messages and introduction
✓ Completely redesigned photo capture component with dual options:
  - Take Photo: Live camera capture with modal preview
  - Upload Photo: File selection from device gallery
✓ Fixed camera functionality with proper stream management and cleanup
✓ Added visual feedback and success states for photo capture process

## System Architecture

### Frontend Architecture
- **Framework**: React with TypeScript and Vite
- **UI Library**: Radix UI components with shadcn/ui styling system
- **Styling**: Tailwind CSS with CSS variables for theming
- **Routing**: Wouter for lightweight client-side routing
- **State Management**: TanStack Query for server state and local storage for user data
- **Mobile-First**: Designed specifically for mobile devices with max-width container

### Backend Architecture
- **Runtime**: Node.js with Express.js server
- **Language**: TypeScript with ES modules
- **Database ORM**: Drizzle ORM with PostgreSQL dialect
- **Database Provider**: Neon Database (serverless PostgreSQL)
- **Storage**: In-memory storage implementation with interface for easy database switching
- **API**: RESTful endpoints for user management, consultations, and recommendations

### Build System
- **Frontend**: Vite with React plugin and TypeScript support
- **Backend**: esbuild for server bundling
- **Development**: Hot module replacement via Vite dev server
- **Production**: Static file serving with Express

## Key Components

### User Flow Pages
1. **Language Selection** - Multi-language support (English, Hindi, Telugu, Marathi)
2. **Welcome Screen** - App introduction with feature highlights
3. **Login/Registration** - Contact-based authentication
4. **Profile Setup** - User demographics (name, age, gender)
5. **Location Permission** - Optional geolocation for environmental factors
6. **Skin Concerns** - Primary concern selection from predefined options
7. **Additional Concerns** - Secondary concern selection (optional)
8. **Chat Consultation** - Multi-step questionnaire with photo capture
9. **Product Recommendations** - AI-generated product suggestions

### Core Features
- **Photo Capture**: Camera integration for facial analysis (front and side photos)
- **Chat Simulation**: Step-by-step consultation questionnaire
- **Product Matching**: Algorithm to match skin concerns with products
- **Responsive Design**: Mobile-optimized UI with touch-friendly interactions

## Data Flow

### User Journey
1. User selects language preference
2. User provides contact information (login/registration)
3. User completes profile setup with demographics
4. User grants location permission (optional)
5. User selects primary and additional skin concerns
6. User completes chat consultation with photos
7. System generates personalized product recommendations
8. User views recommendations with pricing

### Data Storage
- **Users**: Demographics, contact info, preferences
- **Consultations**: Responses, photos, concern selections, status
- **Products**: Catalog with descriptions, pricing, target concerns
- **Recommendations**: Consultation-to-product mappings with reasoning

## External Dependencies

### Core Libraries
- **@neondatabase/serverless**: Serverless PostgreSQL connection
- **drizzle-orm**: Type-safe database ORM
- **@tanstack/react-query**: Server state management
- **wouter**: Lightweight React router
- **@radix-ui/***: Headless UI components
- **tailwindcss**: Utility-first CSS framework

### Development Tools
- **vite**: Build tool and dev server
- **typescript**: Type safety and development experience
- **@replit/vite-plugin-runtime-error-modal**: Development error handling
- **@replit/vite-plugin-cartographer**: Development enhancement

### Media Handling
- **Camera API**: Native browser camera access for photo capture
- **Canvas API**: Image processing and base64 conversion
- **Geolocation API**: Optional location services

## Deployment Strategy

### Development
- **Local Development**: Vite dev server with HMR
- **Database**: Neon serverless PostgreSQL with connection pooling
- **Environment**: NODE_ENV=development with development-specific middleware

### Production
- **Build Process**: 
  1. Vite builds client-side React app to `dist/public`
  2. esbuild bundles server code to `dist/index.js`
- **Server**: Express.js serving static files and API endpoints
- **Database**: Production Neon database with migrations via Drizzle
- **Environment**: NODE_ENV=production with optimized asset serving

### Database Management
- **Schema**: Defined in `shared/schema.ts` with Drizzle
- **Migrations**: Generated and applied via `drizzle-kit`
- **Connection**: Environment-based DATABASE_URL configuration
- **Sessions**: PostgreSQL session store for user persistence

### Asset Management
- **Static Files**: Served from `dist/public` in production
- **Images**: External URLs (Unsplash) for demo content
- **Fonts**: Google Fonts (Inter) for consistent typography
- **Icons**: Lucide React for consistent iconography

### Performance Optimizations
- **Code Splitting**: Vite handles automatic code splitting
- **Tree Shaking**: Dead code elimination in production builds
- **CSS Optimization**: Tailwind purging and PostCSS processing
- **Image Optimization**: Placeholder images with proper sizing