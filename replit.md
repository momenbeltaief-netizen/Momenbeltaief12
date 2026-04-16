# Multi-Restaurant SaaS Digital Menu Platform

## Overview

A multi-tenant SaaS platform where a Super Admin manages multiple restaurant accounts. Each restaurant gets an isolated sub-admin dashboard to manage their own menu, settings, branding, and a unique public menu URL (e.g., `/menu/restaurant-slug`). Customers can browse menus and order via WhatsApp.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **Frontend**: React + Vite + Tailwind CSS + shadcn/ui
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)
- **Object Storage**: Google Cloud Storage (Replit sidecar auth)
- **Routing**: wouter
- **QR Code**: qrcode.react

## Roles & Access Control

### Super Admin
- Login at `/super-admin/login`
- Default credentials: `superadmin` / `superadmin123` (set via `SUPER_ADMIN_USERNAME` / `SUPER_ADMIN_PASSWORD` env vars)
- Full dashboard at `/super-admin` with:
  - **System Overview**: Platform-wide stats (total restaurants, active, inactive, menu items, categories)
  - **Restaurant Management**: Create / Delete / Activate / Deactivate / Reset passwords
  - **Menu Item Override**: View and edit any restaurant's menu items and prices via drawer
  - **Branding Control**: Set logo, primary color, secondary color, background opacity for any restaurant
  - Route protection: redirected to `/super-admin/login` if not authenticated

### Restaurant Sub-Admin
- Login at `/login`
- Only sees and manages their own restaurant's data
- Dashboard, Categories, Items, Settings, Branding — all scoped to their restaurant
- Their public menu is at `/menu/<slug>`
- Route protection: redirected to `/login` if not authenticated; redirected to `/super-admin` if they are a super admin

## Features

- **Multi-tenant isolation**: Every category, menu item, and setting is scoped to a restaurant via `restaurant_id`
- **Unique Public Menu URLs**: Each restaurant gets `/menu/<slug>` (e.g., `/menu/pizza-palace`)
- **Sub-Admin Dashboard**: Stats, WhatsApp number, QR code linked to their specific `/menu/<slug>` URL
- **Categories & Items Management**: Full CRUD, available only to the owning restaurant
- **Image Upload**: Presigned URL upload flow via object storage
- **WhatsApp Ordering**: Customer cart + checkout sends formatted order to restaurant's WhatsApp
- **Cart System**: Add/remove items, floating cart button, checkout modal
- **GPS Location**: Optional customer location sharing during checkout
- **Currency**: Libyan Dinar (د.ل)
- **Per-Restaurant Branding**: Logo URL, primary color, secondary color, background opacity — applied dynamically to public menu

## Authentication System

Tokens are stored in-memory on the server per session. Token payload:
- Super admin: `{ role: "super-admin" }`
- Restaurant: `{ role: "restaurant", restaurantId, restaurantSlug, restaurantName }`

Frontend stores token in `localStorage` as `admin_token`, role as `admin_role`, and restaurant info as `admin_restaurant`.

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

## Database Schema

- `restaurants` — id, name, slug (unique), username (unique), password_hash, is_active, **logo_url, primary_color, secondary_color, bg_opacity**, created_at, updated_at
- `categories` — id, restaurant_id (FK → restaurants), name, description, sort_order, created_at, updated_at
- `menu_items` — id, restaurant_id (FK → restaurants), name, description, price, image_url, category_id (FK → categories), is_available, sort_order, created_at, updated_at
- `settings` — restaurant_id + key (composite PK), value, updated_at

## API Endpoints

### Auth (all roles)
- `POST /api/auth/login` — login (super admin or restaurant; returns token + role)
- `POST /api/auth/logout` — invalidate token
- `GET /api/auth/verify` — verify token + get role/restaurant info

### Super Admin (requires super-admin token)
- `GET /api/super-admin/stats` — platform-wide stats
- `GET /api/super-admin/restaurants` — list all restaurants (with branding fields)
- `POST /api/super-admin/restaurants` — create restaurant
- `PATCH /api/super-admin/restaurants/:id` — update name/password/isActive/branding
- `DELETE /api/super-admin/restaurants/:id` — delete restaurant (cascades)
- `GET /api/super-admin/restaurants/:id/menu-items` — list all menu items for any restaurant
- `PATCH /api/super-admin/restaurants/:id/menu-items/:itemId` — override price/name/availability

### Restaurant Sub-Admin (requires restaurant token — scoped to their restaurant_id)
- `GET/PUT /api/branding` — get/update restaurant branding (logo, colors, opacity)
- `GET/PUT /api/settings` — get/update restaurant settings
- `GET/POST /api/categories` — list/create categories
- `GET/PATCH/DELETE /api/categories/:id` — get/update/delete category
- `GET/POST /api/menu-items` — list/create menu items (optional ?categoryId filter)
- `GET/PATCH/DELETE /api/menu-items/:id` — get/update/delete menu item
- `PATCH /api/menu-items/:id/toggle-availability` — toggle item availability
- `GET /api/dashboard/summary` — dashboard statistics
- `POST /api/storage/uploads/request-url` — request presigned upload URL

### Public (no auth)
- `GET /api/public/menu/:slug` — returns restaurant info + full menu + branding for that slug
- `GET /api/storage/objects/:path` — serve uploaded objects
- `GET /api/health` — health check

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
