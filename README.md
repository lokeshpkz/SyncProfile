# SyncProfile

**Clustered High-Speed Profile Banner Generator API**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Node.js](https://img.shields.io/badge/Node.js-18+-339933.svg)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-4-000000.svg)](https://expressjs.com/)

SyncProfile (`ultra-fast-profile-generator` v2.0.0) is a production-oriented Node.js, Express, and Sharp image-processing API that fetches player profile data and renders custom composite profile banners across selectable backgrounds.

---

## Features

- **High-Performance Image Compositing**: Powered by `sharp` (`services/imageProcessor.js`) with preloaded background assets (`assets/backgrounds/`).
- **Cluster & Compression Ready**: Uses Node.js `cluster`, `compression`, `helmet`, `cors`, and `express-rate-limit`.
- **Input Validation**: Dedicated UID and background ID validation (`utils/validator.js`).
- **Configurable Backgrounds**: Manage banner layouts and coordinates in `config/backgrounds.js`.

---

## Requirements

- Node.js 18+
- npm 9+

---

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/lokeshpkz/SyncProfile.git
   cd SyncProfile
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the server**
   ```bash
   npm start
   # or for development:
   npm run dev
   ```

### Useful Scripts

- `npm start` — Start the production server.
- `npm run dev` — Start the development server.
- `npm test` — Run tests.
- `npm run lint` / `npm run lint:fix` — Lint and auto-fix code style.

---

## API Endpoints

### List Available Backgrounds
`GET /backgrounds`
- Returns the configured background presets (`bg1`, `bg2`, `bg3`, etc.).

### Generate Profile Image
`GET /profile?uid=<player_uid>&bg=<background_id>`

| Parameter | Required | Default | Description |
| --- | --- | --- | --- |
| `uid` | Yes | — | Validated player UID |
| `bg` | No | `1` | Background template ID |

---

## Contributing & Security

- Review [CONTRIBUTING.md](CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
- Report security issues privately via [SECURITY.md](SECURITY.md).

## License

Licensed under the [MIT License](LICENSE).
