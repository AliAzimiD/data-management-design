# Configurable data management

Design notes for an application where users define record types, choose fields and manage rows through a web interface. The two original repositories now share one design space.

## Project status

The repository contains specifications and a [starter package manifest](backend/package.json). The API, database schema, React application and tests have yet to be implemented. There is no installation step for reviewing the design.

## How the pieces fit together

| User action | Proposed API | Design consideration |
| --- | --- | --- |
| Define a record type | GET /api/types, POST /api/types | Keep field identifiers stable when labels change. |
| Build a form | GET /api/fields | Share validation rules between the browser and server. |
| Store and filter records | POST /api/rows, GET /api/rows | Specify range filters and pagination. |
| Move data between tools | POST /api/import, GET /api/export | Report invalid CSV rows with their original line numbers. |

## Project documents

- [Backend design](backend/README.md) covers Express, PostgreSQL and Prisma.
- [Frontend design](frontend/README.md) outlines the React and TypeScript interface.
- [Coding standards](frontend/CODING_STANDARDS.md) and [version control conventions](frontend/VERSION_CONTROL.md) cover both components.

The first implementation milestone could connect a single record type to a form and verify that a CSV round trip preserves its values.
