# Backend design

[Project overview](../README.md)

The following stack and features are proposed. Implementation is pending.

## Tech Stack

- **Node.js**: Backend runtime environment
- **Express**: Web framework for Node.js
- **PostgreSQL**: Relational database
- **Prisma ORM**: Database schema management and query builder
- **Redis**: Caching layer (optional, for future use)
- **Docker**: Containerization for deployment
- **Jest**: Unit testing framework

## Features

- RESTful API for managing:
  - Types (`TypeDefinition`)
  - Fields (`FieldDefinition`)
  - Rows (`Row`)
- CSV import/export with data validation
- Error handling and consistent response structure
- Environment variable support with `.env` files
