# Implementation Plan

## Phase 1 — Backend foundation
- [ ] Scaffold Laravel application in backend/
- [ ] Configure MySQL, environment handling and API v1 routing
- [ ] Install and configure Sanctum
- [ ] Install and configure Spatie Permission
- [ ] Add common API response conventions
- [ ] Add health endpoint and feature tests

## Phase 2 — Catalogue and CMS
- [ ] Garage categories, garages and services
- [ ] Garage-service pivot and public filtering
- [ ] Pages, testimonials, SEO and public settings
- [ ] Media upload and storage policies

## Phase 3 — Customer operations
- [ ] Customer identity resolution rules
- [ ] Booking submission, reference generation and lifecycle
- [ ] Enquiry submission and admin workflow
- [ ] Rate limiting, spam controls and audit trail

## Phase 4 — Admin APIs
- [ ] Admin dashboard metrics
- [ ] CRUD endpoints and authorization policies
- [ ] Role/permission seeders
- [ ] Validation and negative authorization tests

## Phase 5 — Frontend integration
- [ ] Freeze API contract with Next.js
- [ ] Configure CORS/auth based on deployment domains
- [ ] Integrate catalogue, booking and enquiry flows
- [ ] Add end-to-end tests

## Decisions to confirm before migrations
- Is this a single garage business or a directory/marketplace for multiple independent garages?
- Can a garage have multiple branches/locations?
- Are bookings instant-confirmed or manually approved?
- Is appointment availability managed by fixed slots, opening hours, or staff calendars?
- Are service prices fixed, starting-from, or quote-only?
- Which currency, timezone and country are authoritative?
