# Supabase Backend

This folder contains all code and assets for the Supabase backend, including migrations, seeds, edge functions, and type definitions.

## Structure
- `migrations/` - SQL migration files for schema changes
- `seeds/` - Seed scripts for initial/test data
- `functions/` - Supabase Edge functions
- `types/` - Type definitions
- `supabase.env` - Environment variables for Supabase CLI

## Getting Started
1. Install Supabase CLI: https://supabase.com/docs/guides/cli
2. Run migrations: `supabase db push`
3. Seed data: Add scripts to `seeds/` and run manually or via CLI
