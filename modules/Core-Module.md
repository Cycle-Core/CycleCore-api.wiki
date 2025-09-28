# Core Module Documentation

The Core Module is the heart of the CycleCore API, containing all the main business entities and their relationships.

## 📁 Module Structure

```
src/core/
├── core.module.ts              # Main core module
├── core.service.ts             # Core business logic
├── core.controller.ts          # Core API endpoints
├── object-types/               # Object type management
├── objects/                    # Object management
├── lifelines/                  # Lifeline management
└── episodes/                   # Episode management
```

## 🏗️ Entities Overview

### 1. ObjectType Entity
**Purpose**: Defines categories or templates for objects

**Properties**:
- `id`: Primary key (auto-generated)
- `name`: Type name (required, trimmed)
- `objects`: Related objects (one-to-many)
- `createdAt`: Creation timestamp
- `updatedAt`: Last update timestamp

**Relationships**:
- One ObjectType can have many Objects

### 2. Object Entity
**Purpose**: Represents physical or logical entities with lifecycles

**Properties**:
- `id`: Primary key (auto-generated)
- `name`: Object name (required, trimmed)
- `tracker`: Optional tracking identifier
- `objectType`: Reference to ObjectType (required)
- `lifeline`: Reference to Lifeline (optional)
- `createdAt`: Creation timestamp  
- `updatedAt`: Last update timestamp

**Relationships**:
- Many Objects belong to one ObjectType
- One Object can have one Lifeline (optional)

### 3. Lifeline Entity  
**Purpose**: Manages the lifecycle of an object

**Properties**:
- `id`: Primary key (auto-generated)
- `name`: Lifeline name (required)
- `object`: Reference to Object (one-to-one)
- `episodes`: Related episodes (one-to-many)
- `createdAt`: Creation timestamp
- `updatedAt`: Last update timestamp

**Relationships**:
- One Lifeline belongs to one Object
- One Lifeline can have many Episodes

### 4. Episode Entity
**Purpose**: Represents events or phases within a lifeline

**Properties**:
- `id`: Primary key (auto-generated)
- `name`: Episode name (required)
- `description`: Optional description
- `lifeline`: Reference to Lifeline (required)
- `createdAt`: Creation timestamp
- `updatedAt`: Last update timestamp

**Relationships**:
- Many Episodes belong to one Lifeline

## 🔄 Business Logic

### Object Creation Workflow
1. **Create ObjectType** (e.g., "Vehicle", "Equipment")
2. **Create Object** with reference to ObjectType
3. **Optionally create Lifeline** for the object
4. **Add Episodes** to track lifecycle events

### Deletion Safety
- **ObjectType**: Cannot be deleted if objects reference it
- **Object**: Can be deleted (lifeline becomes orphaned)
- **Lifeline**: Cannot be deleted if episodes exist
- **Episode**: Can be freely deleted

### Validation Rules
- **Names**: Cannot be empty or whitespace-only
- **Relationships**: Foreign keys are validated before creation
- **Dependencies**: Checked before deletion

## 🎯 Use Cases

### Example 1: Vehicle Management
```
ObjectType: "Vehicle"
└── Object: "Car ABC-123"
    └── Lifeline: "Car ABC-123 Lifecycle"
        ├── Episode: "Manufacturing"
        ├── Episode: "In Service"
        ├── Episode: "Maintenance"
        └── Episode: "Decommissioned"
```

### Example 2: Equipment Tracking  
```
ObjectType: "Medical Equipment"
└── Object: "MRI Scanner #001"
    └── Lifeline: "MRI Lifecycle"
        ├── Episode: "Installation"
        ├── Episode: "Calibration"
        ├── Episode: "Active Use"
        └── Episode: "Under Maintenance"
```

## 🔧 Configuration

The Core Module is automatically imported into the main AppModule:

```typescript
@Module({
  imports: [
    DatabaseModule,
    CoreModule, // Includes all core functionality
  ],
})
export class AppModule {}
```

## 📊 Performance Considerations

- **Eager Loading**: ObjectType is eagerly loaded with Objects
- **Relations**: Use explicit relations in queries for other entities  
- **Indexing**: Foreign keys are automatically indexed
- **Pagination**: Supported through `max` query parameter

## 🚨 Error Handling

All services implement consistent error handling:
- **404**: Entity not found
- **400**: Validation errors or business rule violations
- **500**: Unexpected server errors

Common error scenarios:
- Creating object with non-existent ObjectType
- Deleting ObjectType with existing objects
- Creating episode without valid Lifeline