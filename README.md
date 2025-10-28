# TicketApp Multi-Implementation

This workspace contains multiple implementations of the TicketApp: React, Vue, and (planned) Twig (PHP). Shared visual assets are in `assets/`.

Folders:

- `assets/` — shared wave and decorative shapes used by all versions.
- `react-app/` — React + Vite implementation (complete).
- `vue-app/` — Vue 3 + Vite implementation (complete).
- `twig-app/` — (planned) Twig/PHP implementation.

Run the apps locally

- React

  ```powershell
  cd react-app
  npm install
  npm run dev
  # or build: npm run build
  ```

- Vue

- Vue

  ```powershell
  cd vue-app
  npm install
  npm run dev
  # or build: npm run build
  ```

- Twig (PHP)

  ```powershell
  cd twig-app
  composer install
  cd public
  php -S localhost:8000
  # then open http://localhost:8000
  ```

Each app includes a per-app `README.md` with more details.
