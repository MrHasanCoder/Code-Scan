# Overview

SecureCode Analyzer is a web-based security code review platform built with a modern full-stack architecture. The application enables users to upload code files or paste code directly for security vulnerability analysis, generating comprehensive PDF reports with detailed vulnerability descriptions and remediation guidance. The platform features a clean dashboard interface for tracking scan history, viewing statistics, and managing security assessments across multiple programming languages.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
The client-side is built with **React 18** using TypeScript and follows a component-based architecture with:
- **Routing**: wouter for lightweight client-side routing
- **State Management**: TanStack Query (React Query) for server state management and caching
- **UI Framework**: shadcn/ui components built on top of Radix UI primitives
- **Styling**: Tailwind CSS with custom design tokens and CSS variables for theming
- **Build Tool**: Vite for fast development and optimized production builds

## Backend Architecture
The server follows a **RESTful API** pattern using:
- **Framework**: Express.js with TypeScript
- **Database ORM**: Drizzle ORM for type-safe database operations
- **Authentication**: Replit Authentication with OpenID Connect and Passport.js
- **Session Management**: PostgreSQL-backed sessions using connect-pg-simple
- **File Processing**: Multer for handling file uploads with size limits
- **API Design**: Modular route handlers with centralized error handling and request logging

## Database Design
PostgreSQL database with the following core entities:
- **Users**: Stores user profile information (required for Replit Auth)
- **Sessions**: Session storage table (mandatory for Replit Auth)
- **Scans**: Tracks code analysis requests with metadata
- **Vulnerabilities**: Detailed security findings linked to scans
- **Reports**: Generated PDF report metadata and file paths

The schema uses UUIDs for primary keys and includes proper indexing for performance.

## Security Analysis Engine
Custom vulnerability detection system with:
- **Pattern Matching**: Regex-based detection for common security issues (XSS, code injection, sensitive data exposure)
- **Language Support**: Extensible pattern definitions for JavaScript and other languages
- **Severity Classification**: Four-tier severity system (critical, high, medium, low)
- **CWE Mapping**: Common Weakness Enumeration identifiers for standardized vulnerability classification

## PDF Report Generation
Automated report generation using:
- **PDFKit**: Node.js library for creating formatted PDF documents
- **Report Structure**: Executive summary, vulnerability details, severity breakdowns, and remediation guidance
- **File Management**: Reports stored in organized directory structure with unique identifiers

## File Upload System
Secure file handling with:
- **Upload Limits**: 10MB maximum file size restriction
- **Temporary Storage**: Files processed in memory with cleanup after analysis
- **Content Validation**: File type and content verification before processing

## Authentication & Authorization
Integrated Replit Authentication providing:
- **OAuth 2.0/OIDC**: Secure authentication flow with Replit's identity provider
- **Session Security**: HTTP-only cookies with secure flags and configurable TTL
- **User Management**: Automatic user provisioning and profile synchronization
- **Route Protection**: Middleware-based authentication checks for protected endpoints

# External Dependencies

## Database Services
- **Neon Database**: Serverless PostgreSQL hosting with connection pooling
- **@neondatabase/serverless**: WebSocket-enabled database client for serverless environments

## Authentication Provider
- **Replit Auth**: OpenID Connect identity provider
- **Passport.js**: Authentication middleware with OpenID Client strategy

## UI Component Libraries
- **Radix UI**: Headless UI primitives for accessibility and keyboard navigation
- **Lucide React**: Feather-inspired icon library
- **shadcn/ui**: Pre-built component system with consistent design patterns

## Development Tools
- **TypeScript**: Type safety across frontend and backend
- **Vite**: Development server and build tool with HMR
- **Drizzle Kit**: Database migration and schema management tools
- **ESBuild**: Fast JavaScript bundler for production builds

## Runtime Dependencies
- **TanStack Query**: Async state management with caching and background updates
- **React Hook Form**: Form validation and management
- **date-fns**: Date manipulation and formatting utilities
- **clsx/tailwind-merge**: Conditional CSS class utilities