# Getting Started

## Prerequisites

- Node.js 18+
- PostgreSQL 13+
- npm or yarn

## Installation

```bash
# Clone the repository
git clone https://github.com/your-org/cyclecore-api.git
cd cyclecore-api

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env
# Edit .env with your database credentials

# Run database migrations
npm run migration:run

# Start the development server
npm run start:dev
```

## Environment Variables

```env
DB_HOST=localhost
DB_PORT=5432
DB_USERNAME=your_username
DB_PASSWORD=your_password
DB_NAME=cycle_core
TYPEORM_SYNC=true
```

## First API Call

Test your setup by creating an object type:

```bash
curl -X POST http://localhost:3000/object-types \
  -H "Content-Type: application/json" \
  -d '{"name": "Vehicle"}'
```

## Next Steps

- Understand Core Concepts
- Explore API Endpoints
- Run Tests