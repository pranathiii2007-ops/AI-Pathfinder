# PathFinder Pro

> **Guided Career Path & Opportunity Discovery for Indian Students**

PathFinder Pro helps students make informed career decisions after 10th, Intermediate, and B.Tech. Explore streams, internships, scholarships, and career paths — all in one place.

---

## Features

- **AI-Powered Career Counseling** — Interactive chat that assesses your interests, strengths, and personality to recommend best-fit career paths
- **Stream Explorer** — Detailed breakdowns of MPC, BiPC, CEC, HEC, and more (CBSE, ICSE, State Board)
- **After 10th / 12th Guidance** — Step-by-step roadmaps for every major academic stage
- **College & Entrance Exam Info** — JEE, NEET, CLAT, CA, NID, NATA, and 20+ exams covered
- **Internship & Scholarship Finder** — Curated opportunities for students across India
- **B.Tech Career Paths** — Explore branches like CSE, ECE, EEE, Mechanical, Civil, and more

---

## Tech Stack

| Layer        | Technology                                      |
| ------------ | ----------------------------------------------- |
| **Frontend** | React 18, TypeScript, Vite                      |
| **Styling**  | Tailwind CSS, shadcn/ui, Framer Motion          |
| **Backend**  | Supabase (Auth, Database, Edge Functions)        |
| **AI**       | Google Gemini (via Supabase Edge Functions)      |
| **Routing**  | React Router v6                                 |
| **State**    | TanStack React Query                            |
| **Charts**   | Recharts                                        |

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or higher recommended)
- npm (comes with Node.js)

### Installation

```bash
# Clone the repository
git clone https://github.com/your-username/pathfinder-pro.git

# Navigate into the project directory
cd pathfinder-pro

# Install dependencies
npm install

# Start the development server
npm run dev
```

The app will be available at `http://localhost:8080`.

### Environment Variables

Create a `.env` file in the root directory with the following:

```env
VITE_SUPABASE_PROJECT_ID=your_supabase_project_id
VITE_SUPABASE_PUBLISHABLE_KEY=your_supabase_anon_key
VITE_SUPABASE_URL=https://your-project.supabase.co
```

---

## Project Structure

```
pathfinder-pro/
├── public/                  # Static assets
├── src/
│   ├── components/          # Reusable UI components
│   ├── data/                # Static data and constants
│   ├── hooks/               # Custom React hooks
│   ├── integrations/        # Supabase client and API integrations
│   ├── lib/                 # Utility functions
│   ├── pages/               # Page-level components
│   ├── App.tsx              # Root app component with routing
│   ├── main.tsx             # Entry point
│   └── index.css            # Global styles and Tailwind config
├── supabase/
│   └── functions/           # Supabase Edge Functions (AI chat, etc.)
├── index.html               # HTML entry point
├── tailwind.config.ts       # Tailwind CSS configuration
├── vite.config.ts           # Vite build configuration
└── package.json
```

---

## Available Scripts

| Command           | Description                                |
| ----------------- | ------------------------------------------ |
| `npm run dev`     | Start the development server               |
| `npm run build`   | Build for production                       |
| `npm run preview` | Preview the production build               |
| `npm run lint`    | Run ESLint for code quality checks         |

---

## Deployment

Build the production bundle and deploy the `dist/` folder to any static hosting provider:

```bash
npm run build
```

Recommended hosting options:
- [Vercel](https://vercel.com)
- [Netlify](https://netlify.com)
- [Cloudflare Pages](https://pages.cloudflare.com)

Make sure to configure the environment variables on your hosting platform.

---

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m "Add your feature"`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## License

This project is open source and available under the [MIT License](LICENSE).
