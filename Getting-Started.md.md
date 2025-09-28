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