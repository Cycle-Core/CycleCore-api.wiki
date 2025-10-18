# API Endpoints Documentation

Complete reference for all CycleCore API endpoints.

## 🌍 Base URL
```
http://localhost:3000
```

## 📋 Response Format

All responses follow this structure:
```json
{
  "data": {}, // Response data
  "message": "Success message",
  "statusCode": 200
}
```

Error responses:
```json
{
  "message": ["Error messages"],
  "error": "Error type",
  "statusCode": 400
}
```

---

## 🏷️ Object Types API

### Create Object Type
```http
POST /object-types
Content-Type: application/json

{
  "name": "Vehicle"
}
```

**Response:**
```json
{
  "id": 1,
  "name": "Vehicle",
  "createdAt": "2025-09-28T10:00:00Z",
  "updatedAt": "2025-09-28T10:00:00Z"
}
```

### Get All Object Types
```http
GET /object-types?max=10
```

**Parameters:**
- `max` (optional): Maximum number of results (default: 10)

**Response:**
```json
[
  {
    "id": 1,
    "name": "Vehicle",
    "createdAt": "2025-09-28T10:00:00Z",
    "updatedAt": "2025-09-28T10:00:00Z"
  }
]
```

### Get Object Type by ID
```http
GET /object-types/1
```

### Export Object Type
```http
GET /object-types/1/export
```

**Description:** Downloads the object type data as a JSON file.

**Response:** File download with content:
```json
{
  "id": 1,
  "name": "Vehicle",
  "createdAt": "2025-09-28T10:00:00Z",
  "updatedAt": "2025-09-28T10:00:00Z"
}
```

### Import Object Type
```http
POST /object-types/import
Content-Type: multipart/form-data

file: [JSON file]
```

**File Format Requirements:**
```json
{
  "name": "Imported Vehicle Type"
}
```

**Features:**
- Validates imported JSON against CreateObjectTypeDto schema
- Automatically trims whitespace from name field
- Returns detailed validation errors if file format is invalid
- Creates new object type from imported data

**Success Response:**
```json
{
  "id": 2,
  "name": "Imported Vehicle Type",
  "createdAt": "2025-09-28T10:00:00Z",
  "updatedAt": "2025-09-28T10:00:00Z"
}
```

**Error Response (Invalid File):**
```json
{
  "message": "Validation failed for imported file",
  "errors": [
    {
      "property": "name",
      "constraints": {
        "isNotEmpty": "name must not be an empty string"
      }
    }
  ],
  "statusCode": 400
}
```

### Update Object Type
```http
PATCH /object-types/1
Content-Type: application/json

{
  "name": "Updated Vehicle Type"
}
```

### Delete Object Type
```http
DELETE /object-types/1
```

**Note:** Will fail if objects reference this type.

---

## 📦 Objects API

### Create Object
```http
POST /objects
Content-Type: application/json

{
  "name": "Car ABC-123",
  "objectTypeId": 1,
  "tracker": "ABC123",
  "lifelineId": 1
}
```

**Required Fields:**
- `name`: Object name
- `objectTypeId`: Reference to existing ObjectType

**Optional Fields:**
- `tracker`: Tracking identifier
- `lifelineId`: Reference to existing Lifeline

### Get All Objects
```http
GET /objects?max=20
```

### Get Object by ID
```http
GET /objects/1
```

**Response includes relationships:**
```json
{
  "id": 1,
  "name": "Car ABC-123",
  "tracker": "ABC123",
  "objectType": {
    "id": 1,
    "name": "Vehicle"
  },
  "lifeline": {
    "id": 1,
    "name": "Car Lifecycle"
  },
  "createdAt": "2025-09-28T10:00:00Z",
  "updatedAt": "2025-09-28T10:00:00Z"
}
```

### Update Object
```http
PATCH /objects/1
Content-Type: application/json

{
  "name": "Updated Car Name",
  "objectTypeId": 2
}
```

### Delete Object
```http
DELETE /objects/1
```

---

## 🔄 Lifelines API

### Create Lifeline
```http
POST /lifelines
Content-Type: application/json

{
  "name": "Equipment Lifecycle"
}
```

### Get All Lifelines
```http
GET /lifelines
```

**Response includes related object:**
```json
[
  {
    "id": 1,
    "name": "Equipment Lifecycle",
    "object": {
      "id": 1,
      "name": "Car ABC-123"
    },
    "createdAt": "2025-09-28T10:00:00Z",
    "updatedAt": "2025-09-28T10:00:00Z"
  }
]
```

### Get Lifeline by ID
```http
GET /lifelines/1
```

### Update Lifeline
```http
PATCH /lifelines/1
Content-Type: application/json

{
  "name": "Updated Lifecycle Name"
}
```

### Delete Lifeline
```http
DELETE /lifelines/1
```

**Note:** Will fail if episodes exist or object references this lifeline.

---

## 📺 Episodes API

### Create Episode
```http
POST /episodes
Content-Type: application/json

{
  "name": "Manufacturing Phase",
  "description": "Initial manufacturing process",
  "lifelineId": 1
}
```

**Required Fields:**
- `name`: Episode name
- `lifelineId`: Reference to existing Lifeline

**Optional Fields:**
- `description`: Episode description

### Get All Episodes
```http
GET /episodes
```

### Get Episodes by Lifeline
```http
GET /episodes?lifelineId=1
```

**Response:**
```json
[
  {
    "id": 1,
    "name": "Manufacturing Phase",
    "description": "Initial manufacturing process",
    "lifeline": {
      "id": 1,
      "name": "Equipment Lifecycle"
    },
    "createdAt": "2025-09-28T10:00:00Z",
    "updatedAt": "2025-09-28T10:00:00Z"
  }
]
```

### Get Episode by ID
```http
GET /episodes/1
```

### Update Episode
```http
PATCH /episodes/1
Content-Type: application/json

{
  "name": "Updated Episode Name",
  "description": "Updated description"
}
```

### Delete Episode
```http
DELETE /episodes/1
```

---

## ⚠️ Error Codes

| Status Code | Description | Example |
|-------------|-------------|---------|
| 200 | Success | Request completed successfully |
| 400 | Bad Request | Validation errors, missing required fields, invalid file format |
| 404 | Not Found | Entity with specified ID doesn't exist |
| 409 | Conflict | Cannot delete due to dependencies |
| 500 | Server Error | Unexpected server error |

## 📝 Validation Rules

### Name Fields
- Cannot be empty
- Cannot contain only whitespace
- Automatically trimmed

### File Import
- Must be valid JSON format
- Must contain valid object type data
- File size limits apply (handled by multer)

### Relationships
- Foreign key IDs must reference existing entities
- Dependencies are checked before deletion

### Query Parameters
- `max`: Must be a positive number
- `lifelineId`: Must be a valid lifeline ID

## 🔍 Example Workflows

### Complete Object Lifecycle Setup
```bash
# 1. Create object type
POST /object-types
{"name": "Vehicle"}

# 2. Create object
POST /objects  
{"name": "Car-001", "objectTypeId": 1}

# 3. Create lifeline
POST /lifelines
{"name": "Car-001 Lifecycle"}

# 4. Link object to lifeline
PATCH /objects/1
{"lifelineId": 1}

# 5. Add episodes
POST /episodes
{"name": "Manufacturing", "lifelineId": 1}

POST /episodes  
{"name": "In Service", "lifelineId": 1}
```

### Import/Export Workflow
```bash
# 1. Export existing object type
GET /object-types/1/export
# Downloads: vehicle-type.json

# 2. Import to create new type
POST /object-types/import
# Upload: modified-vehicle-type.json
```

### Query Related Data
```bash
# Get object with all relationships
GET /objects/1

# Get all episodes for a lifeline
GET /episodes?lifelineId=1

# Get lifeline with its object
GET /lifelines/1
```