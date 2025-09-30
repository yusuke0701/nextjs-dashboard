# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Next.js 15+ App Router dashboard application built as part of the Next.js tutorial course. It's a financial dashboard for managing invoices and customers, using PostgreSQL as the database.

## Development Commands

- **Start dev server**: `npm run dev` (uses Turbopack)
- **Build**: `npm run build`
- **Start production**: `npm run start`

## Architecture

### Directory Structure

- `app/` - Next.js App Router application code
  - `lib/` - Shared utilities and data access layer
    - `data.ts` - Database query functions using `postgres` library
    - `definitions.ts` - TypeScript type definitions for domain models (User, Customer, Invoice, Revenue)
    - `utils.ts` - Utility functions (e.g., formatCurrency)
    - `placeholder-data.ts` - Seed data
  - `ui/` - React components organized by feature
    - `dashboard/` - Dashboard-specific components
    - `invoices/` - Invoice management components
    - `customers/` - Customer management components
    - `fonts.ts` - Font definitions
  - `page.tsx` - Root page
  - `layout.tsx` - Root layout with global styles

### Key Technologies

- **Framework**: Next.js (latest) with App Router
- **Database**: PostgreSQL via `postgres` library (not Prisma)
- **Authentication**: NextAuth v5.0.0-beta.25
- **Styling**: Tailwind CSS with custom theme extensions
- **UI Icons**: Heroicons
- **Forms**: @tailwindcss/forms plugin
- **Validation**: Zod
- **TypeScript**: Strict mode enabled

### Database Access Pattern

All database queries go through the `postgres` library (imported as `sql` in `app/lib/data.ts`). The connection uses the `POSTGRES_URL` environment variable with SSL required. Types are manually defined in `definitions.ts` rather than auto-generated.

### Path Aliases

The project uses `@/*` as an alias for the root directory (configured in `tsconfig.json`). Import from `@/app/lib/data` or `@/app/ui/components` instead of relative paths.

### Environment Setup

Copy `.env.example` to `.env.local` and populate:

- `POSTGRES_URL` and related Postgres connection strings
- `AUTH_SECRET` (generate with `openssl rand -base64 32`)
- `AUTH_URL` (defaults to `http://localhost:3000/api/auth`)

### Pagination and Search

Invoices use server-side pagination with 6 items per page (defined in `ITEMS_PER_PAGE` in `data.ts`). Search is implemented via ILIKE queries on multiple fields (name, email, amount, date, status).
