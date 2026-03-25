# SOAP305 - SOAP Protocol User Management System

**A modern SOAP API implementation for user management with Next.js frontend and Express.js backend.**

## 📋 Features

- ✅ SOAP XML Protocol Implementation
- ✅ User CRUD Operations (Create, Read, Update, Delete)
- ✅ PostgreSQL Database with Prisma ORM
- ✅ Next.js React Frontend
- ✅ Docker Compose for Easy Deployment
- ✅ Type-Safe TypeScript

## 🏗️ Project Structure

```
soap305/
├── client/                 # Next.js Frontend Application
│   ├── app/               # App directory (Next.js latest)
│   ├── components/        # React Components
│   ├── soapStructure/     # SOAP XML structures
│   ├── utils/             # Utility functions
│   └── package.json
│
├── server/                # Express.js Backend API
│   ├── src/
│   │   ├── soap/          # SOAP protocol implementation
│   │   ├── handlers/      # Request handlers
│   │   ├── services/      # Business logic
│   │   ├── routes/        # API routes
│   │   ├── types/         # TypeScript types
│   │   └── db/            # Database connection
│   ├── prisma/            # ORM schema & migrations
│   └── package.json
│
└── docker-compose.yml     # Docker services configuration
```

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- Node.js 18+ (for local development)
- npm or yarn

### Using Docker (Recommended)

```bash
# Clone repository
git clone https://github.com/YOUR_USERNAME/soap305.git
cd soap305

# Create .env file from example
cp .env.example .env

# Start all services
docker-compose up --build

# Access the application
# Frontend: http://localhost:3000
# Backend API: http://localhost:4000
# Database: postgresql://localhost:5433
```

### Local Development Setup

```bash
# Install server dependencies
cd server
npm install
npm run dev

# In another terminal, install client dependencies
cd client
npm install
npm run dev
```

## 📝 API Documentation

### SOAP Endpoints

**Create User**
```xml
POST /api/soap HTTP/1.1
Content-Type: text/xml

<?xml version="1.0" encoding="UTF-8"?>
<Envelope>
    <Body>
        <CreateUser>
            <name>John Doe</name>
            <email>john@example.com</email>
            <age>30</age>
        </CreateUser>
    </Body>
</Envelope>
```

**Get All Users**
```xml
POST /api/soap HTTP/1.1
Content-Type: text/xml

<?xml version="1.0" encoding="UTF-8"?>
<Envelope>
    <Body>
        <ListUsers />
    </Body>
</Envelope>
```

## 🗄️ Database Schema

### User Model
```prisma
model User {
  id        String   @id @default(cuid())
  name      String
  age       Int
  email     String   @unique
  createdAt DateTime @default(now())
}
```

## 🔧 Technology Stack

| Component | Technology |
|-----------|------------|
| **Frontend** | Next.js 16, React 19, TypeScript |
| **Backend** | Express.js 5, Node.js, TypeScript |
| **Database** | PostgreSQL 17 |
| **ORM** | Prisma 6 |
| **Styling** | Tailwind CSS 4 |
| **XML Processing** | xml2js |

## 📦 Dependencies

### Client Dependencies
- `next` - React framework
- `react` - UI library
- `axios` - HTTP client
- `xml2js` - XML parsing
- `tailwindcss` - CSS framework

### Server Dependencies
- `express` - Web framework
- `prisma` - ORM
- `@prisma/client` - Prisma client
- `xml2js` - XML parsing
- `cors` - CORS middleware
- `dotenv` - Environment variables
- `typescript` - TS support

## 🐳 Docker Compose Services

- **client**: Next.js frontend (port 3000)
- **server**: Express backend (port 4000)
- **db**: PostgreSQL database (port 5433)

## 📚 Development

### Database Migrations

```bash
cd server

# Create a new migration
npx prisma migrate dev --name your_migration_name

# View database
npx prisma studio
```

### Code Quality

```bash
# Lint check in client
cd client
npm run lint

# Format code
npx prettier --write .
```

## 🐛 Environment Variables

Create a `.env` file in the root directory:

```env
# Server
PORT=4000
NODE_ENV=development

# Database
DATABASE_URL=postgresql://soap_user:soap_password@db:5432/soap305_db
POSTGRES_USER=soap_user
POSTGRES_PASSWORD=soap_password
POSTGRES_DB=soap305_db

# Client
NEXT_PUBLIC_API_URL=http://localhost:4000/api
```

## 🚢 Deployment

### Docker Deployment
```bash
docker-compose up -d
```

### Production Build
```bash
# Frontend
cd client
npm run build

# Backend
cd server
npm run build
```

## 📄 License

ISC License - See LICENSE file for details

## 👤 Author

Your Name

## 🤝 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open Pull Request

## 📞 Support

For issues and questions, please open an issue on GitHub.

---

**Built with ❤️ using SOAP Protocol**
