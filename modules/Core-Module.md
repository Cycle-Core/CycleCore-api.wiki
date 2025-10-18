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

**Features**:
- ✅ CRUD operations
- ✅ Import/Export functionality
- ✅ File validation
- ✅ Dependency checking before deletion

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

### Import/Export Workflow
1. **Export ObjectType** as JSON file for backup/sharing
2. **Import ObjectType** from JSON file with validation
3. **File validation** ensures data integrity
4. **Error handling** provides detailed feedback

### Deletion Safety
- **ObjectType**: Cannot be deleted if objects reference it
- **Object**: Can be deleted (lifeline becomes orphaned)
- **Lifeline**: Cannot be deleted if episodes exist
- **Episode**: Can be freely deleted

### Validation Rules
- **Names**: Cannot be empty or whitespace-only
- **Relationships**: Foreign keys are validated before creation
- **Dependencies**: Checked before deletion
- **File imports**: JSON structure and content validation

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

### Example 3: Data Migration/Backup
```
1. Export existing ObjectTypes: GET /object-types/1/export
2. Modify exported JSON file as needed
3. Import to new system: POST /object-types/import
4. Validate imported data automatically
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

### Import/Export Configuration
- **File upload**: Handled by `@nestjs/platform-express` with `FileInterceptor`
- **Validation**: Uses `class-validator` and `class-transformer`
- **File types**: JSON format only
- **Security**: Input sanitization and validation

## 📊 Performance Considerations

- **Eager Loading**: ObjectType is eagerly loaded with Objects
- **Relations**: Use explicit relations in queries for other entities  
- **Indexing**: Foreign keys are automatically indexed
- **Pagination**: Supported through `max` query parameter
- **File Processing**: Efficient JSON parsing and validation
- **Memory Management**: File uploads are processed in memory (suitable for JSON files)

## 🚨 Error Handling

All services implement consistent error handling:
- **404**: Entity not found
- **400**: Validation errors, business rule violations, or invalid file format
- **500**: Unexpected server errors

Common error scenarios:
- Creating object with non-existent ObjectType
- Deleting ObjectType with existing objects
- Creating episode without valid Lifeline
- Importing invalid JSON file format
- File upload errors

### Import-Specific Errors
- **Invalid JSON**: Malformed JSON file
- **Schema validation**: Missing or invalid fields
- **Type validation**: Incorrect data types
- **Business rules**: Duplicate names or constraint violations

## 🔒 Security Features

### Input Validation
- **Whitelist validation**: Only allowed properties accepted
- **Sanitization**: Automatic trimming and cleaning
- **Type checking**: Strong TypeScript typing
- **File validation**: JSON structure verification

### Data Integrity
- **Foreign key constraints**: Database-level integrity
- **Transaction handling**: Atomic operations
- **Rollback capability**: Failed operations don't corrupt data
- **Validation pipelines**: Multi-layer validation

## 📈 Extensibility

The Core Module is designed for easy extension:
- **New entities**: Follow existing patterns
- **Additional features**: Leverage existing validation and error handling
- **Import/Export**: Easily extendable to other entities
- **Custom validation**: Add business-specific rules
- **File formats**: Can be extended to support CSV, XML, etc.