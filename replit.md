# Telemetry Data Transformation Tool

## Overview

This is a web-based telemetry data transformation tool that converts JSON data between different message formats. The application automatically detects whether uploaded JSON data is in "Format 1" (with `text/ts/user` fields) or "Format 2" (with `msg/time/from` fields) and transforms it into a unified format with `message/timestamp/sender` fields. It features a developer-focused interface with side-by-side data visualization, real-time transformation, and JSON export capabilities.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework**: React 18 with TypeScript using Vite as the build tool

**Routing**: Wouter for client-side routing (lightweight React Router alternative)

**State Management**: 
- React Query (@tanstack/react-query) for server state management and data fetching
- Local component state for UI interactions

**UI Component Library**: 
- Radix UI primitives for accessible, unstyled components
- shadcn/ui design system ("new-york" style variant)
- Tailwind CSS for styling with custom CSS variables for theming
- Support for light/dark themes with localStorage persistence

**Design System**:
- Material Design principles with code-editor aesthetics (VSCode/GitHub inspired)
- Custom typography using Inter for UI and JetBrains Mono/Fira Code for code display
- Responsive breakpoints: mobile (base), tablet (md), desktop (lg)
- Custom color system with HSL values for easy theme customization

**Key UI Components**:
- `UploadZone`: Drag-and-drop file upload with JSON validation
- `DataPanel`: Side-by-side display of original and transformed data
- `JsonViewer`: Syntax-highlighted JSON display with custom rendering
- `ControlBar`: Download and clear actions with transformation status
- `ThemeToggle`: Light/dark mode switcher

### Backend Architecture

**Runtime**: Node.js with Express server

**Language**: TypeScript with ES Modules

**Server Structure**:
- `server/index.ts`: Main Express server setup with request logging
- `server/routes.ts`: API route handlers and transformation logic
- `server/static.ts`: Static file serving for production builds
- `server/vite.ts`: Vite development server integration with HMR
- `server/storage.ts`: In-memory user storage interface (currently unused but scaffolded)

**Data Transformation Logic**:
- Automatic format detection based on field presence
- Format 1 transformation: Direct field mapping with timestamp parsing
- Format 2 transformation: ISO string to milliseconds conversion
- Zod schema validation for request/response data

**API Endpoints**:
- `POST /api/transform`: Accepts JSON array, detects format, returns transformed data

**Build Process**:
- Client: Vite builds React app to `dist/public`
- Server: esbuild bundles server code to `dist/index.cjs`
- Selective dependency bundling to optimize cold start times

### Data Storage

**Current State**: In-memory storage using Map data structures

**Storage Interface** (`IStorage`):
- User CRUD operations scaffolded but not actively used
- Designed for future database integration

**Schema Definitions** (`shared/schema.ts`):
- Zod schemas for type-safe data validation
- `format1ItemSchema`: text/ts/user structure
- `format2ItemSchema`: msg/time/from structure
- `unifiedMessageSchema`: message/timestamp/sender target format
- Request/response schemas for API contract validation

**Database Configuration**:
- Drizzle ORM configured for PostgreSQL
- Schema file location: `shared/schema.ts`
- Migrations output directory: `./migrations`
- Database URL from environment variable `DATABASE_URL`
- Currently configured but not actively used in the transformation workflow

### External Dependencies

**Core Framework Dependencies**:
- `express`: Web server framework (v4.21.2)
- `react`: UI library (v18)
- `vite`: Frontend build tool and dev server
- `wouter`: Lightweight client-side routing
- `@tanstack/react-query`: Server state management (v5.60.5)

**UI Component Libraries**:
- `@radix-ui/*`: Headless UI component primitives (20+ components)
- `lucide-react`: Icon library
- `tailwindcss`: Utility-first CSS framework
- `class-variance-authority`: Component variant management
- `cmdk`: Command palette component

**Form & Validation**:
- `zod`: Schema validation and type inference (v3.23+)
- `@hookform/resolvers`: React Hook Form integration
- `drizzle-zod`: Drizzle ORM to Zod schema conversion

**Database & ORM**:
- `drizzle-orm`: TypeScript ORM (v0.39.3)
- `pg`: PostgreSQL client
- `connect-pg-simple`: PostgreSQL session store

**Build & Development Tools**:
- `tsx`: TypeScript execution for Node.js
- `esbuild`: Fast JavaScript bundler for server code
- `@replit/vite-plugin-*`: Replit-specific development plugins
- `postcss` & `autoprefixer`: CSS processing

**Utility Libraries**:
- `date-fns`: Date manipulation (v3.6.0)
- `nanoid`: Unique ID generation
- `clsx` & `tailwind-merge`: Conditional CSS class merging

**Type Safety**:
- Full TypeScript support across client and server
- Shared type definitions in `shared/` directory
- Path aliases configured: `@/` (client), `@shared/` (shared), `@assets/` (assets)