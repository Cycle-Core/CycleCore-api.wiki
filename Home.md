# CycleCore API Documentation

Welcome to the CycleCore API documentation! This API provides lifecycle management capabilities for objects through a hierarchical system.

## 🚀 Quick Start

```bash
# Install dependencies
npm install

# Start development server
npm run start:dev

# Run tests
npm test
```

## 📋 Table of Contents

- [Core Module Overview](./wiki/Core-Module.md)
- [API Endpoints](./wiki/API-Endpoints.md)
- [Authentication](./wiki/Authentication.md)
- [Database Schema](./wiki/Database-Schema.md)
- [Contributing](./wiki/Contributing.md)

## 🏗️ Architecture Overview

The CycleCore API is built using **NestJS** with **TypeORM** and **PostgreSQL**. The system manages:

- **Object Types**: Categories/templates for objects
- **Objects**: Physical or logical entities with lifecycles
- **Lifelines**: Lifecycle management for objects
- **Episodes**: Events or phases within a lifeline

## 🔗 Entity Relationships

```
ObjectType (1) ←→ (N) Object (1) ←→ (1) Lifeline (1) ←→ (N) Episode
```

## 🛠️ Tech Stack

- **Framework**: NestJS
- **Database**: PostgreSQL
- **ORM**: TypeORM
- **Validation**: class-validator, class-transformer
- **Testing**: Jest
- **Documentation**: Swagger (coming soon)

## 📞 Support

For questions or issues, please create an issue in this repository.