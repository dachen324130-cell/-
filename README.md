# Dacheng Web

A modern full-stack web application built with Next.js, TypeScript, Tailwind CSS, Prisma, and NextAuth.

## Features

- ⚡ **Next.js 14** - Modern React framework with App Router
- 🎨 **Tailwind CSS** - Utility-first CSS framework
- 🔐 **NextAuth.js** - Authentication solution
- 📦 **Prisma** - Modern ORM for database
- 📝 **TypeScript** - Type-safe development
- 🎯 **ESLint** - Code quality
- 🪝 **React Hook Form** - Efficient form handling
- 📡 **Axios** - HTTP client
- 🎭 **Lucide Icons** - Beautiful icons

## Getting Started

### Prerequisites

- Node.js 18+ 
- PostgreSQL database (or configure your own in `.env`)

### Installation

1. Clone the repository
```bash
git clone https://github.com/dachen324130-cell/-.git
cd dacheng-web
```

2. Install dependencies
```bash
npm install
```

3. Set up environment variables
```bash
cp .env.example .env
# Edit .env with your database and configuration
```

4. Run Prisma migrations
```bash
npx prisma migrate dev
```

5. Start the development server
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm start` - Start production server
- `npm run lint` - Run ESLint
- `npm run prisma:generate` - Generate Prisma client
- `npm run prisma:migrate` - Run database migrations
- `npm run prisma:studio` - Open Prisma Studio

## Project Structure

```
├── app/                  # Next.js App Router
├── prisma/              # Database schema and migrations
├── public/              # Static assets
├── lib/                 # Utility functions
├── components/          # Reusable React components
├── pages/               # API routes (if using Pages Router)
└── .env.example         # Environment variables template
```

## Database Setup

This project uses PostgreSQL by default. Update your `.env` file with:

```
DATABASE_URL="postgresql://user:password@localhost:5432/dacheng_web"
```

Then run migrations:

```bash
npx prisma migrate dev
```

## Authentication

NextAuth.js is configured for authentication. Add your authentication providers in `app/api/auth/[...nextauth]/route.ts`.

## Learn More

- [Next.js Documentation](https://nextjs.org/docs)
- [Prisma Documentation](https://www.prisma.io/docs/)
- [NextAuth.js Documentation](https://next-auth.js.org/)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)

## License

MIT
