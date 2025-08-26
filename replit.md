# ElectroComm AI

## Overview

ElectroComm AI is a specialized chat application for Electronics and Communication Engineering, designed to assist with Verilog/VHDL programming, STM32 HAL development, circuit design, and communication systems. The application features a modern React frontend with a Node.js/Express backend, providing real-time AI-powered assistance for hardware engineers and embedded systems developers.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter for lightweight client-side routing
- **State Management**: TanStack React Query for server state management
- **UI Components**: Radix UI primitives with shadcn/ui design system
- **Styling**: Tailwind CSS with custom dark theme for engineering workflows
- **Build Tool**: Vite for fast development and optimized production builds

### Backend Architecture
- **Runtime**: Node.js with Express.js framework
- **Language**: TypeScript with ESM modules
- **API Design**: RESTful endpoints for conversations and messages
- **Code Analysis**: Integrated OpenAI GPT-4o for specialized electronics engineering assistance
- **Development Server**: Custom Vite integration for full-stack development experience

### Data Storage Solutions
- **Database**: PostgreSQL with Drizzle ORM for type-safe database operations
- **Schema**: Conversation-based message storage with metadata support for code analysis
- **Fallback Storage**: In-memory storage implementation for development/testing
- **Migration System**: Drizzle Kit for database schema management

### AI Integration
- **Model**: OpenAI GPT-4o with specialized system prompts for electronics engineering
- **Capabilities**: Verilog/VHDL code analysis, STM32 HAL programming, circuit design assistance
- **Code Analysis**: Real-time syntax checking and optimization suggestions
- **Context**: Electronics-focused responses with practical, production-ready guidance

### Development Features
- **Hot Reload**: Vite HMR for rapid frontend development
- **Type Safety**: Full TypeScript coverage across frontend, backend, and shared schemas
- **Error Handling**: Runtime error overlays and comprehensive error boundaries
- **Code Formatting**: Syntax highlighting with language-specific support for hardware description languages

## External Dependencies

### Core Dependencies
- **@neondatabase/serverless**: PostgreSQL database connectivity for Neon cloud database
- **drizzle-orm**: Type-safe database operations and query building
- **drizzle-zod**: Schema validation integration
- **openai**: Official OpenAI API client for GPT-4o integration

### UI and Styling
- **@radix-ui/***: Comprehensive set of accessible UI primitives
- **tailwindcss**: Utility-first CSS framework with custom design tokens
- **class-variance-authority**: Type-safe variant generation for component styling
- **react-syntax-highlighter**: Code syntax highlighting for hardware description languages

### Development Tools
- **vite**: Fast build tool and development server
- **@replit/vite-plugin-***: Replit-specific development enhancements
- **tsx**: TypeScript execution for server-side development
- **esbuild**: Fast JavaScript bundler for production builds

### Data and Forms
- **@tanstack/react-query**: Server state management and caching
- **@hookform/resolvers**: Form validation with Zod schema integration
- **zod**: Runtime type validation and schema definition
- **date-fns**: Date manipulation and formatting utilities

### Session and Storage
- **connect-pg-simple**: PostgreSQL session store for Express sessions
- **nanoid**: Secure unique identifier generation for conversations and messages