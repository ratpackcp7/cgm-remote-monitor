# Nightscout CGM Remote Monitor — Codebase Analysis

## Project Overview

**Nightscout** (v15.0.2) is an open-source, web-based **Continuous Glucose Monitor (CGM)** system that allows patients and caregivers to remotely view glucose data in real-time. It reads Sensor Glucose Values (SGV) from a MongoDB database, displays them graphically, predicts values 0.5 hours ahead using an autoregressive second-order model (AR2), and generates alarms for high/low values.

- **License:** AGPL-3.0
- **Repository:** nightscout/cgm-remote-monitor

---

## Key Metrics

| Metric | Value |
|---|---|
| Version | 15.0.2 |
| Source files (lib/) | 176 JS files, ~35,200 LOC |
| Test files (tests/) | 89 JS files, ~13,200 LOC |
| Static assets | 133 files |
| View templates | 15 files |
| Runtime dependencies | 68 |
| Dev dependencies | 18 |
| Test-to-code ratio | ~37% |
| Node.js | ^14.x or ^16.x |
| Default port | 1337 |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Runtime | Node.js 14.x/16.x |
| Framework | Express 4.17.1 |
| Database | MongoDB (driver 3.6.0) |
| Real-time | Socket.io ~4.5.4 |
| Templating | EJS 3.1.8 |
| Charting | D3.js 5.16.0 |
| DOM | jQuery 3.5.1 |
| Bundler | Webpack 5.74.0 + Babel 7.18.10 |
| Testing | Mocha 8.4.0 + Should.js + Supertest |
| Coverage | NYC (Istanbul) 14.1.1 |
| Linting | ESLint 7.19.0 + eslint-plugin-security |
| Security | Helmet 4.0.0, DOMPurify 2.2.6, JWT 9.0.0 |
| CI/CD | GitHub Actions → Docker Hub |
| Containers | Docker (node:16.16.0-alpine) |

---

## Architecture

### Directory Structure

```
cgm-remote-monitor/
├── lib/                    # Backend application code
│   ├── server/             # Server core (entry, app, env, boot, websocket)
│   ├── api/                # API v1 (entries, treatments, devices, food)
│   ├── api2/               # API v2 (properties, summary)
│   ├── api3/               # API v3 (generic CRUD, Swagger docs)
│   ├── plugins/            # 40+ plugin modules
│   ├── admin_plugins/      # Admin plugins
│   ├── report_plugins/     # Report generation plugins
│   ├── authorization/      # JWT + role-based ACL
│   ├── storage/            # MongoDB and OpenAPS storage
│   ├── middleware/          # Express middleware
│   ├── client/             # Client-side utilities
│   ├── data/               # Data loading and delta calculation
│   ├── profile/            # Glucose target profiles
│   └── report/             # Reporting functionality
├── static/                 # Client-side assets (CSS, JS, images, audio)
├── views/                  # EJS templates (dashboard, admin, reports, clocks)
├── bundle/                 # Webpack bundle source files
├── webpack/                # Webpack configuration
├── tests/                  # Mocha test suite (76 test files)
├── testing/                # Test data population utilities
├── translations/           # i18n localization files
├── docs/                   # Documentation and templates
└── server.js               # Legacy entry point
```

### Boot Sequence

```
server.js (entry)
  └─ lib/server/server.js
       └─ bootevent.js (sequential phases)
            ├─ startBoot         → Event bus, admin notifications
            ├─ checkNodeVersion  → Validate Node.js LTS
            ├─ checkEnv          → Load environment via env.js
            ├─ augmentSettings   → Optional external config import
            ├─ checkSettings     → Validate MONGODB_URI, API_SECRET
            ├─ setupStorage      → MongoDB connection + retry logic
            ├─ setupAuthorization→ JWT + Shiro-style permissions
            └─ setupInternals    → Plugins, middleware, notifications
       └─ app.js → Express routes + security headers
       └─ websocket.js → Socket.io real-time layer
```

### Data Flow

```
CGM Device → API endpoint (entries/treatments) → MongoDB
                                                     ↓
                                        Data Loader (merge + dedup)
                                                     ↓
                                        Plugin Processing (IOB, COB, alarms)
                                                     ↓
                                        WebSocket broadcast → Browser clients
```

---

## API Layer

Three API versions coexist:

### API v1 (`/api/v1`)
Core CRUD endpoints for CGM data:
- `/entries` — Glucose readings
- `/treatments` — Insulin/carb treatments
- `/profile` — User profiles
- `/devicestatus` — Device status/battery
- `/food` — Food database
- `/notifications`, `/activity` — Events
- `/alexa`, `/googlehome` — Voice assistant integrations
- `/status` — Server status

### API v2 (`/api/v2`)
- `/properties` — Server properties
- `/summary` — Data summary
- `/notifications-v2` — V2 notification format

### API v3 (`/api/v3`)
Modern RESTful API with generic collection operations:
- CRUD on all collections (entries, treatments, profile, food, devicestatus, settings)
- `/version`, `/lastModified`, `/status`
- History tracking, 50MB body limit
- Full Swagger documentation at `/api3-docs`

---

## Plugin System

40+ plugins provide the core clinical and monitoring features. Plugins implement standard hooks:

- `setProperties()` — Initialize plugin properties
- `checkNotifications()` — Check for alarm conditions
- `visualizeAlarm()` — Render alarm information
- `updateVisualisation()` — Update UI displays

### Plugin Categories

| Category | Plugins |
|---|---|
| Glucose | `bgnow`, `rawbg`, `direction`, `ar2` (prediction) |
| Insulin/Carbs | `iob` (insulin on board), `cob` (carbs on board), `boluswizardpreview` |
| Device | `pump`, `openaps`, `loop`, `xdripjs`, `upbat` |
| Age tracking | `cannulaage`, `sensorage`, `insulinage`, `batteryage` |
| Alarms | `simplealarms`, `errorcodes`, `treatmentnotify` |
| Utility | `dbsize`, `basalprofile`, `timeago`, `runtimestate` |

---

## Authentication & Authorization

Multi-layered security model:

1. **API_SECRET** — Master admin key (min 12 chars, 60-bit entropy validation)
2. **JWT Tokens** — Role-based, extracted from Authorization header, query params, or body
3. **Access Tokens** — Stored in auth DB, resolved to subjects + permissions
4. **Permission model** — Apache Shiro-style trie (e.g., `api:treatments:create,update,delete`)
5. **Rate limiting** — IP-based delay on failed auth attempts

### Security Headers
- Helmet.js for HTTP security defaults
- HSTS (HTTP Strict Transport Security)
- Content Security Policy (CSP)
- CORS support (configurable)
- DOMPurify for XSS prevention

---

## Frontend

- **jQuery-based** UI with **D3.js** charting
- Bundled via Webpack into `bundle.app.js` and `bundle.clock.js`
- Socket.io client receives real-time `dataUpdate` events
- Full internationalization via `translations/` (Crowdin integration)

### Views
| Route | View | Purpose |
|---|---|---|
| `/` | index.html (37KB) | Main glucose dashboard |
| `/admin` | adminindex.html | Admin tools |
| `/profile` | profileindex.html | Profile editor |
| `/food` | foodindex.html | Food database editor |
| `/report` | reportindex.html | Reports |
| `/split` | frame.html | 8-user split view |
| `/clock` | clockviews/ | Clock-style displays |

---

## Testing

### Framework
- **Mocha** 8.4.0 with **Should.js** assertions and **Supertest** HTTP testing
- **NYC** for code coverage (lcov + text-summary)
- Timeout: 5000ms (configurable to 30000ms)

### Test Categories (76 test files)
- **API v1/v2/v3** — endpoint CRUD, security, auth, renderers
- **Plugins** — IOB, COB, AR2, alarms, pump, loop, OpenAPS
- **Storage** — MongoDB, OpenAPS storage
- **Security** — Auth, permissions, hash verification
- **Data processing** — Delta calculation, treatment curves
- **Utilities** — Units, times, language, settings

### CI Matrix (GitHub Actions)
- **Node.js**: 14.x, 16.x
- **MongoDB**: 4.4, 5.0, 6.0
- **Total combinations**: 6
- **Additional**: CodeQL security scanning (weekly)

---

## Deployment

| Platform | Configuration |
|---|---|
| Docker | `Dockerfile` (alpine), `docker-compose.yml` (with Traefik TLS) |
| Heroku | `app.json`, `Procfile` |
| Azure | `azuredeploy.json`, `.deployment` |
| Vagrant | `Vagrantfile` |
| IIS | `web.config` |

Docker image published to Docker Hub for `linux/amd64` and `linux/arm64`:
- Dev branch: `latest_dev`, `dev_<SHA>`
- Master branch: `<version>`, `latest`

---

## Strengths

1. **Mature and well-tested** — 37% test-to-code ratio, 76 test files, comprehensive CI matrix
2. **Highly extensible** — 40+ plugin architecture with standardized hooks
3. **Multi-platform deployment** — Docker, Heroku, Azure, Vagrant out of the box
4. **Real-time architecture** — WebSocket-based with efficient delta calculations
5. **Strong security posture** — Multi-layered auth, CSP, HSTS, rate limiting, CodeQL
6. **API versioning** — Three API generations with Swagger documentation
7. **Internationalization** — Full i18n with Crowdin integration
8. **Medical-grade alarms** — Configurable thresholds with escalation and push notifications

## Areas for Improvement

1. **Node.js version** — CI tests 14.x/16.x (both EOL). Dockerfile pins 16.16.0. Should upgrade to 18.x/20.x LTS.
2. **Frontend modernization** — jQuery + D3 with no component framework. A React/Vue migration would improve maintainability.
3. **ESLint version** — v7 is deprecated; should upgrade to v8+ with flat config.
4. **TypeScript** — No type safety. Given the medical context, TypeScript would reduce runtime errors.
5. **MongoDB driver** — v3.6.0 is outdated; should upgrade and verify compatibility with MongoDB 7.0+.
6. **Test parallelization** — Tests run sequentially; parallel execution would speed up CI.
7. **Bundle size** — Browserified polyfills (crypto, stream, buffer) and jQuery globals via expose-loader add weight. Modern bundling could reduce this.
8. **Dependency currency** — Several dependencies are multiple major versions behind (e.g., Express 4 vs 5, Helmet 4 vs 7).
