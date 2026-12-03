FoodFind — Final University Project

FoodFind is a full-stack web app (PWA) for finding nearby restaurants. Users can browse menus, photos and reviews, and redeem restaurant discounts by scanning a QR code at the venue.

Built as the final project of the Systems Analysis and Development degree at FATEC Ipiranga (São Paulo, Brazil), in the Software Engineering Lab course. Team: Pedro Augusto Dantas Aranda and Vinicius Tofani Siqueira.

🔗 Live demo: add your Render link here (the free tier takes about 1 minute to wake up) 📂 Latest version (4.0.0): FoodFind-4.0.0/FoodFind

<!-- Add 2–3 screenshots here, e.g.: ![Map and search](docs/screenshots/map.png) ![Restaurant profile](docs/screenshots/profile.png) ![Owner dashboard](docs/screenshots/dashboard.png) -->
Highlights
Full-stack JavaScript built from scratch: Node.js 20 with the native http module (no framework), a REST API and a vanilla JS single-page app.
Data layer: SQLite (sql.js) with a versioned schema, automatic migrations, foreign keys with cascading deletes, indexes, transactions and atomic writes. In the cloud, the database and photos are backed up to PostgreSQL (Neon).
Real-world data: live restaurant data from OpenStreetMap (Overpass and Nominatim) merged with restaurants registered in the app, plus filtering, sorting and distance calculation on the server.
95 automated tests (node:test). They start the real server against a temporary database and replace OpenStreetMap with a local mock, so no test needs internet access.
Security and privacy (LGPD, Brazil's equivalent of GDPR): scrypt password hashing, hashed session tokens, rate limiting, CSRF protection, a strict Content Security Policy, upload validation, and user data export and account deletion.
DevOps: Docker image running as a non-root user with a healthcheck and a persistent volume, and deployment to Render as a blueprint.
Features

Customers

Search restaurants near the browser's location (asked only after consent) or by address. The map groups nearby markers, and you can search again in the visible area.
Filter by category, price range, "open now", minimum rating and distance. Sort by distance, rating, name or "For you".
Dietary preferences and allergies (vegan, gluten-free, lactose-free, halal, kosher, etc.). Results are ranked by how well each restaurant fits the user, and the app explains why (Fits, No info, Caution, Doesn't fit).
Restaurant profiles with photos, menu, opening hours (open/closed now in São Paulo time), contacts and reviews (1–5 stars, rating distribution, pagination, edit and delete).
QR code scanner in the browser (BarcodeDetector, with a jsQR fallback) that redeems a discount and issues a voucher with a verification code.

Restaurant owners

Dashboard to create, edit and delete restaurants: details, dietary options, location on the map, up to 12 photos, opening hours and menu.
Claim a restaurant that already exists on OpenStreetMap (an admin approves the claim).
Discount campaigns: create, schedule, pause and track usage limits. QR codes are generated on the server, with a printable A5 poster and SVG download.
Validate vouchers at the counter. Each voucher can be used only once.

Admin

Overview dashboard: users, active accounts, daily visits, redemptions and reviews, with a 14-day chart.
User management, approval of restaurant claims and temporary password resets.

Accessibility and UX

Keyboard navigation, focus-trapped modals, WCAG AA contrast and a layout tested at 360 px.
Installable as a PWA (manifest, icons and a service worker).
Tech stack
Layer	Technologies
Back end	Node.js 20 (native http), REST API, qrcode
Database	SQLite (sql.js), PostgreSQL (pg, Neon) for cloud persistence
Front end	Vanilla JavaScript SPA (hash routing), HTML, CSS, Leaflet, Leaflet.markercluster, jsQR
External data	OpenStreetMap: Overpass API and Nominatim
Testing	node:test, with the real server and mocked external APIs
Infrastructure	Docker and Docker Compose, Render (free tier)
Run locally

Requirements: Node.js 20+. SQLite runs in WebAssembly, so nothing else needs to be installed.

bash
cd FoodFind-4.0.0/FoodFind
npm install
npm run seed     # optional: demo accounts and sample data
npm start        # http://localhost:3000
npm test         # run the automated test suite
With Docker
bash
cd FoodFind-4.0.0/FoodFind
docker compose up --build -d
docker compose ps   # STATUS shows (healthy) once the healthcheck passes
Project structure
FoodFind-4.0.0/FoodFind/
├── server.js        # HTTP server and API routes
├── db.js            # SQLite schema, migrations and atomic writes
├── lib/             # http helpers, validation, security, OpenStreetMap, time zone, remote backup
├── public/          # single-page front end (HTML, CSS, JS), PWA files, icons and fonts
├── scripts/         # seed and backup scripts
├── test/            # automated tests (node:test)
├── docs/            # test plan, technical documentation and user manual (Portuguese)
├── Dockerfile, docker-compose.yml, render.yaml
└── package.json

Earlier sprint versions are kept in the other folders of this repository for reference.

Documentation

The detailed documentation is in Portuguese:

Technical README: every API route, environment variable and technical decision
Technical documentation
User manual
Test plan (PDF)
Authors
Pedro Augusto Dantas Aranda: LinkedIn · pedro.adantas@yahoo.com
Vinicius Tofani Siqueira
