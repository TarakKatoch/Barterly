# Barterly - Exchange Skills, Not Money

Barterly is a modern skill-barter platform where users exchange skills instead of money. Teach guitar, learn coding, share what you know, and learn what you don't. Connect with people who want to learn what you know and trade skills, not cash.

## 🚀 Features

- **Skill Exchange**: Browse and request skill exchanges with other users
- **Real-time Messaging**: Chat with matched users to coordinate skill exchanges
- **User Profiles**: Create detailed profiles showcasing your skills and what you want to learn
- **Rating System**: Rate and review skill exchanges to build trust
- **Category Filtering**: Filter skills by categories (Technology, Music, Creative, Fitness, Languages, Sports, Design, Business, Cooking)
- **Online Presence**: See who's online and available for exchanges
- **Notifications**: Get notified about new messages and barter requests
- **Favorites**: Save profiles you're interested in
- **Admin Panel**: Manage users and content (admin only)
- **Responsive Design**: Works seamlessly on desktop and mobile devices
- **Dark Mode**: Toggle between light and dark themes

## 🛠️ Tech Stack

### Frontend
- **React 18** - UI library
- **TypeScript** - Type safety
- **Vite** - Build tool and dev server
- **React Router** - Client-side routing
- **Tailwind CSS** - Utility-first CSS framework
- **shadcn/ui** - High-quality React components
- **Framer Motion** - Animation library
- **React Hook Form** - Form management
- **Zod** - Schema validation
- **TanStack Query** - Data fetching and caching

### Backend & Database
- **Supabase** - Backend as a Service (PostgreSQL, Authentication, Real-time, Storage)
- **Supabase Edge Functions** - Serverless functions for notifications

### Deployment
- **Docker** - Containerization
- **Nginx** - Web server for production
- **AWS EC2** - Cloud hosting

## 📋 Prerequisites

- Node.js 18+ and npm
- Docker and Docker Compose (for containerized deployment)
- Supabase account and project
- AWS EC2 instance (for production deployment)

## 🔧 Setup

### 1. Clone the Repository

```bash
git clone <repository-url>
cd Barterly
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Environment Variables

Create a `.env` file in the root directory:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_PUBLISHABLE_KEY=your_supabase_anon_key
```

Get these values from your Supabase project settings.

### 4. Run Database Migrations

The database migrations are located in `supabase/migrations/`. Apply them using Supabase CLI or the Supabase dashboard:

```bash
# If using Supabase CLI
supabase db push
```

Or apply migrations manually through the Supabase SQL editor.

### 5. Start Development Server

```bash
npm run dev
```

The application will be available at `http://localhost:8080`

## 🐳 Docker Deployment

### Build and Run Locally

```bash
# Build the image
docker compose build

# Start the container
docker compose up -d

# View logs
docker compose logs -f

# Stop the container
docker compose down
```

The application will be available at `http://localhost:3000`

### Push to Docker Hub

```bash
# Tag the image
docker tag barterly-barterly:latest YOUR_USERNAME/barterly:latest

# Push to Docker Hub
docker push YOUR_USERNAME/barterly:latest
```

## ☁️ EC2 Deployment

### Step 1: Install Docker on EC2

SSH into your EC2 instance and run:

```bash
# Update system packages
sudo apt-get update

# Install Docker
sudo apt-get install -y docker.io docker-compose-plugin

# Start Docker service
sudo systemctl start docker
sudo systemctl enable docker

# Add your user to docker group (optional, to run without sudo)
sudo usermod -aG docker $USER
```

### Step 2: Pull and Run the Image

```bash
# Pull the image from Docker Hub
docker pull YOUR_USERNAME/barterly:latest

# Run the container
docker run -d \
  -p 80:80 \
  --name barterly-app \
  --restart unless-stopped \
  YOUR_USERNAME/barterly:latest
```

Or use docker-compose:

```yaml
# docker-compose.yml
services:
  barterly:
    image: YOUR_USERNAME/barterly:latest
    container_name: barterly-app
    ports:
      - "80:80"
    restart: unless-stopped
```

```bash
docker compose up -d
```

### Step 3: Configure Security Group

In AWS EC2 Console:
1. Go to Security Groups
2. Edit inbound rules
3. Add rule: HTTP (port 80) from anywhere (0.0.0.0/0) or your IP
4. Optionally add HTTPS (port 443) if using SSL

### Step 4: Access Your Application

Your application should now be accessible at:
- `http://your-ec2-public-ip`

## 📁 Project Structure

```
Barterly/
├── public/                 # Static assets
│   ├── favicon.ico
│   ├── placeholder.svg
│   └── robots.txt
├── src/
│   ├── components/        # React components
│   │   ├── auth/         # Authentication components
│   │   ├── home/         # Home page components
│   │   ├── layout/       # Layout components (Navbar, Footer)
│   │   ├── messages/     # Messaging components
│   │   ├── profile/      # Profile components
│   │   ├── skills/       # Skill-related components
│   │   └── ui/           # Reusable UI components
│   ├── hooks/            # Custom React hooks
│   ├── integrations/     # External service integrations
│   │   └── supabase/     # Supabase client and types
│   ├── lib/              # Utility functions
│   ├── pages/            # Page components
│   ├── App.tsx           # Main app component
│   ├── main.tsx          # Entry point
│   └── index.css         # Global styles
├── supabase/
│   ├── functions/        # Supabase Edge Functions
│   └── migrations/       # Database migrations
├── Dockerfile            # Docker image definition
├── docker-compose.yml    # Docker Compose configuration
├── nginx.conf            # Nginx configuration
├── package.json          # Dependencies
├── vite.config.ts        # Vite configuration
├── tailwind.config.ts    # Tailwind CSS configuration
└── tsconfig.json         # TypeScript configuration
```

## 🔑 Key Features Implementation

### Authentication
- Email/password authentication via Supabase Auth
- Session management with automatic token refresh
- Protected routes

### Skill Exchange
- Browse skills with advanced filtering (category, rating, location, language)
- Request skill exchanges
- Accept/decline barter requests
- Track exchange status

### Messaging
- Real-time messaging for accepted exchanges
- Media attachments support
- Scheduled meetings
- Message notifications that clear when viewed

### User Profiles
- Customizable profiles with avatar upload
- Skill portfolio display
- Proof uploads for skill verification
- Rating and review system
- Favorite profiles

### Admin Features
- User management
- Content moderation
- Analytics and insights

## 🧪 Development

### Available Scripts

```bash
npm run dev          # Start development server
npm run build        # Build for production
npm run build:dev    # Build for development
npm run preview      # Preview production build
npm run lint         # Run ESLint
```

### Code Structure

- **Components**: Reusable UI components in `src/components/`
- **Pages**: Route components in `src/pages/`
- **Hooks**: Custom hooks in `src/hooks/`
- **Utils**: Utility functions in `src/lib/`
- **Types**: TypeScript types in `src/integrations/supabase/types.ts`

## 🐛 Troubleshooting

### Container won't start
```bash
docker compose logs
```

### Can't access from browser
- Verify security group allows port 80
- Check if container is running: `docker ps`

### Environment variables not working
- Ensure `.env` file exists with correct variables
- Rebuild the Docker image after changing `.env`

### Build fails
- Clear node_modules and reinstall: `rm -rf node_modules && npm install`
- Check Node.js version: `node --version` (should be 18+)

## 📝 Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `VITE_SUPABASE_URL` | Your Supabase project URL | Yes |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | Your Supabase anon/public key | Yes |

## 🔒 Security

- Row Level Security (RLS) enabled on all Supabase tables
- Environment variables for sensitive data
- Secure authentication via Supabase Auth
- Input validation with Zod schemas

## 📄 License

This project is private and proprietary.

## 👥 Contributing

This is a private project. For issues or questions, please contact the project maintainers.

## 🚀 Deployment Checklist

- [ ] Set up Supabase project
- [ ] Run database migrations
- [ ] Configure environment variables
- [ ] Build Docker image
- [ ] Push to Docker Hub
- [ ] Set up EC2 instance
- [ ] Configure security groups
- [ ] Pull and run Docker image
- [ ] Test application
- [ ] Set up domain (optional)
- [ ] Configure SSL certificate (optional)

## 📞 Support

For support, please contact the development team.

---

Built with ❤️ using React, TypeScript, and Supabase

