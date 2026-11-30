# NEXUS — Personal Knowledge PWA

Real Supabase-backed personal library, notes, collections, learning paths and research tracker. PDF reading uses PDF.js; files are stored in private Supabase Storage. The app includes a local 5-digit lock screen, plus Supabase email authentication for account-level access.


## Features
- Dashboard with live counts and recent resources
- Real library CRUD, link capture and PDF uploads
- PDF.js reader with page navigation, zoom and reading-position saving
- Notes CRUD
- Collections CRUD and resource assignment
- Learning paths and progress tracking
- Research project and status tracking
- Search across library and notes
- PWA shell/offline caching

The PIN screen is a local convenience lock, not strong security. Supabase authentication and RLS protect cloud records/files.
