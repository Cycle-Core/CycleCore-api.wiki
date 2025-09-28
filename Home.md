## 🚀 Feature: Core Module Implementation

### Overview
Implemented the core module with basic CRUD functionality for the main entities: ObjectTypes, Objects, Lifelines, and Episodes.

### ✅ What's Added

#### 🏗️ **Entities & Relationships**
- **ObjectType**: Base type for objects with one-to-many relationship to Objects
- **Object**: Main entity with relationships to ObjectType and Lifeline
- **Lifeline**: Lifecycle management with one-to-one to Object and one-to-many to Episodes  
- **Episode**: Events in lifeline with many-to-one relationship to Lifeline

#### 🔧 **Features**
- Complete CRUD operations for all entities
- Proper TypeORM relationships with cascade options
- Input validation using class-validator and class-transformer
- Safe deletion with dependency validation
- RESTful API endpoints with query parameter support
- Comprehensive error handling with meaningful messages

#### 📋 **API Endpoints**