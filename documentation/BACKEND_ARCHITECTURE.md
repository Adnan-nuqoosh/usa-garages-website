# Backend Architecture

## 1. Application boundaries

Laravel owns business rules, persistence, authentication, authorization, media metadata and the REST API. Next.js consumes the API and owns the public web experience. The frontend must not connect directly to MySQL.

## 2. Suggested Laravel structure

```
backend/
  app/
    Http/
      Controllers/Api/V1/
      Requests/Api/V1/
      Resources/Api/V1/
    Models/
    Policies/
    Services/
    Actions/
    Enums/
  database/
    migrations/
    seeders/
    factories/
  routes/
    api.php
  tests/
    Feature/Api/V1/
```

Keep controllers thin: validate through Form Requests, delegate business operations to Services/Actions, and return API Resources. Use Policies and Spatie permissions for access control.

## 3. Domain modules

### Identity and access
- users: administrators and staff accounts.
- roles and permissions: supplied by Spatie Laravel Permission.
- Sanctum tokens for API authentication.
- Public customers may submit booking/enquiry forms without an admin account; apply rate limits and validation.

### Garage catalogue
- garage_categories: category taxonomy.
- garages: garage identity, contact data, address, location, status and SEO slug.
- services: normalized service catalogue.
- garage_services: many-to-many association, optional price/description/availability per garage.

### Customer operations
- customers: customer contact profile.
- bookings: customer, garage, requested service, appointment time, status and notes.
- enquiries: contact requests with status and internal notes.
- booking status changes should be auditable; never trust a status supplied by a public client.

### Content and configuration
- media: file metadata and storage path.
- pages: editable CMS content.
- testimonials: approved public testimonials.
- settings: key/value configuration with controlled admin access.
- SEO metadata should be associated with public resources/pages rather than duplicated across unrelated tables.

## 4. Database relationship outline

- garage_categories 1—N garages
- garages N—N services through garage_services
- customers 1—N bookings
- garages 1—N bookings
- services 1—N bookings (optional service association, depending on booking requirements)
- customers 1—N enquiries (optional)
- media may be polymorphically attached to garages, services, pages and testimonials
- users N—N roles and roles N—N permissions through Spatie package tables

Use unsigned big integer IDs by default, foreign keys, indexes on foreign keys and lookup fields, timestamps, and soft deletes only where recovery/history is useful. Store appointment timestamps consistently (UTC in the database; convert for presentation).

## 5. Initial schema proposal

### garages
- id
- garage_category_id nullable
- name
- slug unique
- short_description nullable
- description nullable
- email nullable
- phone nullable
- address_line nullable
- city nullable
- state nullable
- postal_code nullable
- country nullable
- latitude/longitude nullable
- status (draft, published, archived)
- published_at nullable
- timestamps, softDeletes

### services
- id, name, slug unique, description nullable, icon nullable, status, sort_order, timestamps

### garage_services
- id, garage_id, service_id, price nullable, description nullable, is_available, timestamps
- unique(garage_id, service_id)

### customers
- id, name, email nullable, phone, timestamps
- Index normalized email/phone as appropriate; do not assume email is unique.

### bookings
- id, booking_reference unique
- customer_id, garage_id, service_id nullable
- requested_at, status (pending, confirmed, in_progress, completed, cancelled, rejected)
- customer_message nullable, internal_notes nullable
- timestamps, softDeletes
- Index customer_id, garage_id, requested_at, status

### enquiries
- id, customer_id nullable, name, email nullable, phone nullable, subject nullable, message
- status (new, in_progress, resolved, spam)
- internal_notes nullable, timestamps

### pages
- id, title, slug unique, body longText, status, meta_title nullable, meta_description nullable, published_at nullable, timestamps

### testimonials
- id, customer_name, role_or_vehicle nullable, body, rating nullable, is_published, sort_order, timestamps

### media
- id, collection, disk, path, original_name, mime_type, size_bytes, alt_text nullable, mediable_type nullable, mediable_id nullable, timestamps
- Validate MIME type, size and image dimensions; never trust file extension alone.

### settings
- id, key unique, value nullable (JSON where suitable), group, is_public, timestamps
- expose only explicitly public settings to unauthenticated callers.

This schema is a baseline. Confirm garage ownership/multi-location requirements and booking rules before locking migrations.

## 6. API response convention

Success:
```json
{
  "success": true,
  "message": "Resource retrieved successfully.",
  "data": {},
  "meta": {}
}
```

Validation/error:
```json
{
  "success": false,
  "message": "The given data was invalid.",
  "errors": {
    "field": ["The field is required."]
  }
}
```

Use correct HTTP status codes (200, 201, 204, 401, 403, 404, 422, 429 and 500). Do not expose stack traces in production.

## 7. Endpoint outline

### Public
- GET `/api/v1/health`
- GET `/api/v1/garages`
- GET `/api/v1/garages/{slug}`
- GET `/api/v1/services`
- GET `/api/v1/pages/{slug}`
- GET `/api/v1/testimonials`
- GET `/api/v1/settings/public`
- POST `/api/v1/bookings`
- POST `/api/v1/enquiries`

### Authentication
- POST `/api/v1/auth/login`
- POST `/api/v1/auth/logout` (authenticated)
- GET `/api/v1/auth/me` (authenticated)

### Admin (authenticated + permission checked)
- GET `/api/v1/admin/dashboard`
- CRUD `/api/v1/admin/garages`
- CRUD `/api/v1/admin/garage-categories`
- CRUD `/api/v1/admin/services`
- CRUD `/api/v1/admin/bookings`
- CRUD `/api/v1/admin/enquiries`
- CRUD `/api/v1/admin/pages`
- CRUD `/api/v1/admin/testimonials`
- CRUD `/api/v1/admin/media`
- GET/PATCH `/api/v1/admin/settings`

For state-changing booking operations, define explicit allowed transitions and record who performed the change.

## 8. Security baseline

- Sanctum authentication for admin API; use secure cookie-based SPA auth when frontend/backend deployment topology supports it, otherwise use carefully managed tokens.
- Apply least-privilege roles and policies.
- Rate-limit login, bookings and enquiries.
- Validate and normalize all user input.
- Use CSRF protections where cookie authentication is used.
- Restrict CORS to known frontend origins.
- Keep secrets out of Git; use environment variables.
- Validate file MIME, size and dimensions; generate safe names.
- Use HTTPS, secure cookies and production error handling.
- Add audit events for sensitive admin actions.
- Test authorization failures as well as successful flows.

## 9. Tests and delivery gates

- Feature tests for public catalogue, booking and enquiry flows.
- Authentication and permission tests for every admin module.
- Validation, rate-limit and file-upload tests.
- Database relationship and deletion behavior tests.
- API contract tests before connecting Next.js.
- Production deployment checklist: environment, migrations, storage link, queue/cache configuration, backups, HTTPS and logs.
