The AI-Assisted Car Marketplace is a full-stack, white-label ready car dealership platform built on Next.js 16 with the App Router and Supabase. It enables prospective buyers to explore vehicle inventories, filter by detailed specifications, curate saved vehicle shortlists, and schedule dealership test drives, whilst providing dealership staff with a comprehensive administrative management suite.

# Features

## Authentication & Account Management
- Email and password sign-up and sign-in with automated user provisioning
- Social authentication via Google OAuth (PKCE flow)
- Passwordless, biometric sign-in via FIDO2 WebAuthn passkeys
- Session lifecycle persistence and cookie-based SSR synchronisation
- Account profile inspection and management

## Vehicle Inventory & Discovery
- Comprehensive inventory exploration with real-time availability filters
- Multi-parameter filtering by make, colour, body type, fuel type, transmission, price, mileage, and model year
- Full vehicle specification views with high-resolution image galleries and feature tags
- User shortlist management with optimistic wishlist toggling
- Direct vehicle listing sharing via deep-linked query parameters

## Test Drive Appointments
- Interactive test drive booking synced to dealership operating hours
- Dynamic time-slot allocation preventing double bookings
- Customer reservation tracking with historical and upcoming appointment views
- In-place cancellation workflow for pending and confirmed reservations

## Dealership Administration
- Centralised dashboard with analytical key performance indicators and trend visualisations
- Vehicle listing management with full create, edit, archive, and image reordering workflows
- Test drive booking oversight with status lifecycle state transitions
- Operating hours scheduling and dealership contact profile configuration
- Dynamic white-label branding customisation (dealership name, logo, and favicon)
- Global 50GB image storage quota monitoring and atomic tracking
