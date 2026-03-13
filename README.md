# AffiliateHub Pro

A comprehensive affiliate marketing platform built with Next.js, Supabase, and modern web technologies. This platform provides a complete solution for managing affiliate products, content creation, and marketing campaigns.

## 🚀 Features

- **Product Management**: Comprehensive affiliate product catalog with categories and metadata
- **Content Creation**: Rich text editor with TipTap for creating engaging content
- **Analytics Dashboard**: Detailed insights and performance metrics
- **User Authentication**: Secure user management with Supabase Auth
- **Responsive Design**: Modern UI built with Tailwind CSS and Headless UI
- **AI Integration**: Google Generative AI for content assistance
- **Real-time Updates**: Built with React hooks and state management

## 🛠️ Tech Stack

- **Frontend**: Next.js 16, React 19, TypeScript
- **Styling**: Tailwind CSS, Headless UI
- **Database**: Supabase (PostgreSQL)
- **Authentication**: Supabase Auth
- **Rich Text Editor**: TipTap
- **State Management**: Zustand
- **Forms**: React Hook Form with Zod validation
- **Charts**: Recharts
- **Animations**: Framer Motion, GSAP

## 📋 Prerequisites

- Node.js 18+ 
- npm or yarn
- Supabase account
- Google Generative AI API key (optional)

## 🚀 Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/[USERNAME]/affiliatehub-pro.git
   cd affiliatehub-pro
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example .env.local
   ```
   
   Fill in your environment variables:
   ```env
   NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
   SUPABASE_SERVICE_ROLE_KEY=your_service_role_key
   GOOGLE_GENERATIVE_AI_API_KEY=your_google_ai_api_key
   ```

4. **Set up Supabase database**
   - Run the SQL files in the root directory in order:
     - `full_setup.sql`
     - `supabase_seed.sql`
     - Any additional sync files as needed

5. **Run the development server**
   ```bash
   npm run dev
   # or
   yarn dev
   ```

6. **Open [http://localhost:3000](http://localhost:3000)** with your browser

## 📁 Project Structure

```
src/
├── app/                 # Next.js app router pages
├── components/          # Reusable React components
├── contexts/           # React contexts
├── hooks/              # Custom React hooks
├── lib/                # Utility libraries and configurations
├── types/              # TypeScript type definitions
└── utils/              # Helper functions
```

## 🗄️ Database Setup

The project uses Supabase as the backend. Follow these steps:

1. Create a new Supabase project
2. Run the provided SQL files in the following order:
   - `full_setup.sql` - Main database schema
   - `supabase_seed.sql` - Initial data seeding
   - Additional sync files as needed

## 🚀 Deployment

### Vercel Deployment

1. **Connect your repository to Vercel**
   - Go to [Vercel Dashboard](https://vercel.com/dashboard)
   - Click "New Project"
   - Import your GitHub repository

2. **Configure Environment Variables**
   - Add all environment variables from `.env.example`
   - Ensure Supabase URL and keys are correctly configured

3. **Deploy**
   - Vercel will automatically build and deploy your application
   - Your app will be available at a `.vercel.app` URL

### Manual Deployment

```bash
# Build the application
npm run build

# Start the production server
npm start
```

## 🧹 Development Commands

```bash
# Development server
npm run dev

# Build for production
npm run build

# Start production server
npm start

# Lint code
npm run lint

# Fix linting issues
npm run lint:fix

# Type checking
npm run type-check
```

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

If you encounter any issues or have questions, please:

1. Check the [Issues](https://github.com/[USERNAME]/affiliatehub-pro/issues) page
2. Create a new issue with detailed information
3. Join our community discussions

## 🔗 Links

- [Next.js Documentation](https://nextjs.org/docs)
- [Supabase Documentation](https://supabase.com/docs)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [Vercel Deployment Guide](https://vercel.com/docs)
