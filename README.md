# Metacors - AI-First Software Agency Website

A premium, world-class AI-first software agency website built with Next.js 15 App Router, TypeScript, Tailwind CSS, and Framer Motion.

## 🚀 Tech Stack

- **Next.js 15** (App Router)
- **TypeScript**
- **Tailwind CSS**
- **Framer Motion**
- **Lucide React** (icons)
- **Radix UI** (headless components)

## 📦 Getting Started

### 1. Install dependencies

```bash
npm install
```

### 2. Run development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

### 3. Build for production

```bash
npm run build
npm start
```

## 📁 Project Structure

```
src/
├── app/                          # Next.js App Router pages
│   ├── page.tsx                  # Homepage
│   ├── layout.tsx                # Root layout with Navbar & Footer
│   ├── about/page.tsx            # About page
│   ├── services/page.tsx         # Services page
│   ├── solutions/page.tsx        # Solutions/Industries page
│   ├── case-studies/page.tsx     # Case Studies page
│   ├── blog/page.tsx             # Blog listing page
│   ├── pricing/page.tsx          # Pricing page
│   ├── contact/page.tsx          # Contact page
│   ├── [country]/[city]/[service]/page.tsx  # Programmatic SEO routes
│   ├── sitemap.ts                # Auto-generated sitemap.xml
│   └── robots.ts                 # robots.txt
│
├── components/
│   ├── layout/
│   │   ├── Navbar.tsx            # Sticky responsive navbar
│   │   └── Footer.tsx            # Full footer with newsletter
│   ├── sections/
│   │   ├── HeroSection.tsx       # Hero with marquee + stats
│   │   ├── ServicesSection.tsx   # 6-service grid
│   │   ├── WhyChooseSection.tsx  # Why choose + galaxy orb
│   │   ├── ProcessSection.tsx    # 6-step process timeline
│   │   ├── CaseStudiesSection.tsx # Case studies + testimonials
│   │   ├── TrustedSection.tsx    # Trusted by brands + world map
│   │   ├── TechStackSection.tsx  # Technology grid
│   │   ├── FAQSection.tsx        # Accordion FAQ
│   │   ├── BlogPreviewSection.tsx # Blog cards preview
│   │   └── CTASection.tsx        # Final CTA with planet visual
│   └── ui/
│       └── WhatsAppFloat.tsx     # Fixed WhatsApp button
│
└── styles/
    └── globals.css               # Global styles, design tokens, animations
```

## 🌐 Programmatic SEO Routes

Dynamic pages auto-generate for:
```
/india/patna/agentic-ai-development
/india/delhi/saas-development
/india/mumbai/ai-automation
/india/bangalore/web-development
/usa/new-york/ai-chatbot-development
... and 300+ more combinations
```

Each page includes:
- ✅ SEO-optimized H1, title, meta description
- ✅ OpenGraph tags
- ✅ Canonical URL
- ✅ LocalBusiness JSON-LD schema
- ✅ BreadcrumbList JSON-LD schema
- ✅ FAQPage JSON-LD schema
- ✅ City-specific FAQs
- ✅ Nearby cities internal links
- ✅ Industries served section

## 🎨 Design System

### Colors
- **Background**: `#0a0a0a` (dark)
- **Primary**: `#7c3aed` (purple)
- **Accent Yellow**: `#f5c518`
- **Accent Blue**: `#3b82f6`

### Typography
- **Display**: Space Grotesk (headings)
- **Body**: Inter
- **Mono**: JetBrains Mono

### Design Patterns
- Glassmorphism cards (`.glass-card`)
- Gradient text (`.gradient-text`)
- Primary/secondary buttons (`.btn-primary`, `.btn-secondary`)
- Section padding (`.section-padding`)

## 🚀 Deploy on Vercel

```bash
npm install -g vercel
vercel --prod
```

Or push to GitHub and connect to Vercel dashboard.

## ✅ Features Checklist

- [x] Sticky responsive navbar
- [x] Hero section with animated marquee
- [x] Services grid (9 services)
- [x] Why Choose section with galaxy orb
- [x] 6-step process timeline
- [x] Case studies + testimonials
- [x] Trusted by brands section
- [x] Tech stack grid
- [x] FAQ accordion
- [x] Blog preview cards
- [x] Final CTA section
- [x] WhatsApp floating button
- [x] Footer with newsletter
- [x] About page
- [x] Services page (all 9 services)
- [x] Solutions/Industries page
- [x] Case Studies page
- [x] Blog listing page
- [x] Pricing page
- [x] Contact page with form
- [x] Programmatic SEO routes (300+ pages)
- [x] Auto sitemap.xml
- [x] robots.txt
- [x] JSON-LD structured data
- [x] TypeScript throughout
- [x] Mobile responsive

## 📝 Customization

1. Update company info in `src/app/layout.tsx`
2. Update WhatsApp number in `src/components/ui/WhatsAppFloat.tsx`
3. Update email/phone in `src/app/contact/page.tsx`
4. Add real images to `public/images/`
5. Customize colors in `tailwind.config.ts`

---

Built with ❤️ by Metacors — AI-First Software Agency
