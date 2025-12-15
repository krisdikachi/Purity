# Royal Puritan Foundation

A modern, faith-based website dedicated to empowering youth through sexual purity education and mentorship. Built with Next.js 15, this platform provides a supportive community for individuals seeking to live lives of integrity and purpose.

## 🌟 Features

- **Hero Section** - Engaging landing page with mission overview
- **Mission & Values** - Clear presentation of organization's purpose and core values (Integrity, Support, Growth)
- **Service Times** - Information about regular services and gatherings
- **Upcoming Events** - Calendar of upcoming activities and events
- **Sermon Archives** - Repository of past sermons and teachings
- **Join Us** - Call-to-action section for new members
- **Responsive Design** - Fully responsive layout optimized for all devices
- **Modern UI** - Beautiful, accessible interface built with shadcn/ui components
- **Performance Optimized** - Built with Next.js 15 for optimal performance and SEO

## 🛠️ Tech Stack

- **Framework**: [Next.js 15.3.8](https://nextjs.org/) with App Router
- **Language**: TypeScript 5
- **Styling**: Tailwind CSS 4
- **UI Components**: [shadcn/ui](https://ui.shadcn.com/) (Radix UI primitives)
- **Form Handling**: React Hook Form with Zod validation
- **Icons**: Lucide React
- **Fonts**: Geist Sans, Geist Mono, Dancing Script (Google Fonts)
- **Smooth Scrolling**: Lenis
- **Analytics**: Vercel Analytics
- **Deployment**: Optimized for Vercel

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** 18.17 or later
- **npm** or **yarn** package manager
- **Git** for version control

## 🚀 Getting Started

### Installation

1. **Clone the repository**
   ```bash
   git clone <your-repository-url>
   cd RP/rp
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Run the development server**
   ```bash
   npm run dev
   # or
   yarn dev
   ```

4. **Open your browser**
   
   Navigate to [http://localhost:3000](http://localhost:3000) to see the application.

### Build for Production

```bash
npm run build
npm run start
# or
yarn build
yarn start
```

## 📁 Project Structure

```
rp/
├── app/                    # Next.js App Router
│   ├── layout.tsx         # Root layout with metadata
│   ├── page.tsx           # Home page
│   └── globals.css        # Global styles
├── component/             # Main application components
│   ├── header.tsx         # Site header/navigation
│   ├── hero.tsx           # Hero section
│   ├── Mission.tsx        # Mission and values section
│   ├── ServiceTimes.tsx   # Service times component
│   ├── UpcomingEvents.tsx # Events calendar
│   ├── SermonArchives.tsx # Sermon archive section
│   ├── JoinUs.tsx         # Join us call-to-action
│   └── footer.tsx         # Site footer
├── components/            # Reusable UI components (shadcn/ui)
│   └── ui/                # UI component library
├── lib/                   # Utility functions
│   └── utils.ts           # Helper utilities (cn function, etc.)
├── public/                # Static assets
│   └── ...                # Images and static files
├── hooks/                 # Custom React hooks
├── next.config.ts         # Next.js configuration
├── tailwind.config.js     # Tailwind CSS configuration
├── tsconfig.json          # TypeScript configuration
└── package.json           # Dependencies and scripts
```

## 📜 Available Scripts

- `npm run dev` - Start development server with Turbopack
- `npm run build` - Build the application for production
- `npm run start` - Start the production server
- `npm run lint` - Run ESLint to check code quality

## 🎨 Customization

### Colors

The project uses a custom color palette defined in Tailwind CSS:
- Primary: `#1c0f57` (Deep purple)
- Accent: `#F8BD57` (Golden yellow)
- Secondary: `#AA06BF` (Purple)

You can customize these colors in your `globals.css` or Tailwind configuration.

### Components

This project uses shadcn/ui components, which can be customized by:
1. Modifying the component files in `components/ui/`
2. Adjusting Tailwind classes in component files
3. Using the `cn()` utility for conditional styling

### Fonts

Custom fonts are configured in `app/layout.tsx`:
- Geist Sans (primary font)
- Geist Mono (monospace)
- Dancing Script (decorative)

## 🔧 Configuration

### Environment Variables

Create a `.env.local` file in the root directory for environment-specific variables:

```env
# Add your environment variables here
# Example:
# NEXT_PUBLIC_SITE_URL=https://yoursite.com
```

### Next.js Configuration

The project uses Next.js 15 with default configuration. You can modify `next.config.ts` for:
- Image optimization settings
- Redirects and rewrites
- Environment variables
- Custom webpack configuration

## 📱 Deployment

### Vercel (Recommended)

The easiest way to deploy is using [Vercel](https://vercel.com):

1. Push your code to GitHub
2. Import your repository in Vercel
3. Vercel will automatically detect Next.js and configure the build settings
4. Deploy!

### Other Platforms

You can also deploy to other platforms that support Next.js:
- Netlify
- AWS Amplify
- Railway
- Self-hosted with Node.js

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is private and proprietary. All rights reserved.

## 🆘 Support

For support and inquiries, please contact:
- Email: [Your Email]
- Website: [Your Website URL]

## 🙏 Acknowledgments

- Built with [Next.js](https://nextjs.org/)
- UI components from [shadcn/ui](https://ui.shadcn.com/)
- Icons from [Lucide](https://lucide.dev/)
- Fonts from [Google Fonts](https://fonts.google.com/)

---

**Note**: Make sure to update social media links, contact information, and other organization-specific details in the component files before deploying to production.

