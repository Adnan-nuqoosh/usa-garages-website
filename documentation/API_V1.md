# API Contract (v1)

Base URL: `/api/v1`

All request and response bodies use JSON except multipart media uploads. Paginated list endpoints return `data` and `meta` with current_page, per_page, total and last_page.

## Public catalogue

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /health | Health check |
| GET | /garages | Published garage list; filters: search, category, city, service |
| GET | /garages/{slug} | Published garage details and available services |
| GET | /services | Active service catalogue |
| GET | /pages/{slug} | Published page content and SEO |
| GET | /testimonials | Published testimonials |
| GET | /settings/public | Allowlisted public settings |

## Public submissions

### POST /bookings
Example:
```json
{
  "garage_id": 1,
  "service_id": 2,
  "requested_at": "2027-01-15T10:30:00Z",
  "customer": {
    "name": "Customer Name",
    "email": "customer@example.com",
    "phone": "+971500000000"
  },
  "message": "Please confirm availability."
}
```
Validate that the garage is published, service is offered by the garage, requested time is valid, and contact details satisfy the configured rules. Generate booking_reference on the server. New public bookings always start as pending.

### POST /enquiries
```json
{
  "name": "Customer Name",
  "email": "customer@example.com",
  "phone": "+971500000000",
  "subject": "Service question",
  "message": "Please contact me."
}
```

## Authentication

- POST /auth/login
- POST /auth/logout (auth:sanctum)
- GET /auth/me (auth:sanctum)

Protect admin endpoints with auth:sanctum and granular permissions.

## Admin endpoint groups

| Resource | Endpoints |
|---|---|
| Dashboard | GET /admin/dashboard |
| Garages | GET, POST /admin/garages; GET, PUT/PATCH, DELETE /admin/garages/{id} |
| Categories | CRUD /admin/garage-categories |
| Services | CRUD /admin/services |
| Bookings | GET /admin/bookings; GET, PATCH /admin/bookings/{id}; POST /admin/bookings/{id}/transition |
| Enquiries | CRUD /admin/enquiries |
| Pages | CRUD /admin/pages |
| Testimonials | CRUD /admin/testimonials |
| Media | GET, POST /admin/media; DELETE /admin/media/{id} |
| Settings | GET, PATCH /admin/settings |

Use explicit permission names such as garages.view, garages.create, garages.update, garages.delete; services.view/create/update/delete; bookings.view/update/transition; enquiries.view/update/delete; content.manage; settings.manage; users.manage.

## Booking lifecycle

```
pending -> confirmed -> in_progress -> completed
   |          |             |
   +--------> cancelled <---+
   +--------> rejected
```
Only authorized staff may transition bookings. Validate transitions on the server and record actor, timestamp and optional reason. Prevent invalid transitions and double-booking according to the business rules decided before implementation.

## Error handling

- 401 unauthenticated
- 403 authenticated but unauthorized
- 404 missing/unpublished resource
- 409 conflict (e.g. unavailable booking slot)
- 422 validation error
- 429 rate limited

Never return internal notes, private customer fields, unpublished records or internal settings through public endpoints.
