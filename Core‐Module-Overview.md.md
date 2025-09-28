# Core Module Overview

The Core Module is the heart of CycleCore API, providing essential entity management and relationship handling.

## 🏛️ Architecture

```mermaid
graph TB
    OT[ObjectType] -->|1:N| O[Object]
    O -->|1:1| L[Lifeline]
    L -->|1:N| E[Episode]
```

## 🧩 Components

### Modules
- **ObjectTypesModule**: Manages object categories
- **ObjectsModule**: Handles individual objects
- **LifelinesModule**: Manages object lifecycles
- **EpisodesModule**: Records lifecycle events

### Common Patterns

#### Entity Structure
All entities follow a consistent pattern:
```typescript
@Entity()
export class EntityName {
    @PrimaryGeneratedColumn()
    id: number;

    @Column()
    name: string;

    @CreateDateColumn()
    createdAt: Date;

    @UpdateDateColumn()
    updatedAt: Date;
}
```

#### Service Structure
All services implement standard CRUD operations:
- `create(dto)` - Create new entity
- `findAll(options?)` - List entities
- `findOne(id)` - Get specific entity
- `update(id, dto)` - Update entity
- `remove(id)` - Delete entity

#### Controller Structure
All controllers follow RESTful conventions:
- `POST /` - Create
- `GET /` - List all
- `GET /:id` - Get one
- `PATCH /:id` - Update
- `DELETE /:id` - Delete

## 🔄 Data Flow

1. **Create ObjectType** (e.g., "Vehicle", "Person")
2. **Create Object** with ObjectType reference
3. **Create Lifeline** linked to Object
4. **Add Episodes** to track lifecycle events

## 🔒 Validation & Safety

- Input validation using class-validator
- Relationship validation before creation
- Safe deletion with dependency checks
- Proper error handling with HTTP status codes