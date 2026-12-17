# Admin Dashboard — Technology Stack & Local Setup Guide

This document describes the technology used to build the Admin Dashboard and
the steps needed to run it on a Windows, macOS or Linux computer.

---

## 1. Technology Stack

| Area | Technology | Version |
|---|---|---|
| Language | JavaScript (ES modules) with JSX | — |
| UI library | React | 19.x |
| Build tool / dev server | Vite | 7.x |
| Routing | React Router | 7.x |
| State management and API calls | Redux Toolkit + RTK Query | 2.x |
| UI components | Ant Design (antd) | 6.x |
| Styling | Tailwind CSS | 4.x |
| Icons | Lucide React, React Icons, Ant Design Icons | — |
| Charts | Recharts | 3.x |
| Rich text editor | TipTap | 3.x |
| Notifications | React Toastify | 11.x |
| Code quality | ESLint | 9.x |

**Architecture:** This is a single-page web application (SPA). It runs entirely
in the browser and has no server code of its own. All data comes from the
backend REST API:

```
https://api.yishoma.com
```

The API address is set in `src/redux/constants/data/baseUrl.ts`.

**Authentication:** An admin signs in through `POST /admin/login`. The returned
token is stored in the browser (`localStorage` if "Remember me" is ticked,
otherwise `sessionStorage`) and sent with every request as
`Authorization: Bearer <token>`. Only accounts with the role `Admin` or
`Super_Admin` can open the dashboard.

**Dashboard modules:** Dashboard overview, User Management (including
promoting a user to Admin or back to User), Event Management, Orders,
Settings (profile, About Us, Privacy Policy, Terms & Conditions).

---

## 2. What to Install on the Computer

You only need **two things**. Nothing else (no database, no Docker, no Python,
no Java) is required.

### 2.1 Node.js (includes npm)
- Required version: **Node.js 20.19 or newer** (22 LTS or 24 LTS recommended).
  This is a Vite 7 requirement. The project was developed on Node 24.
- Download the **LTS** installer from https://nodejs.org and run it with the
  default options.
- Check the install by opening a terminal (Command Prompt, PowerShell or
  Terminal) and running:

  ```
  node -v
  npm -v
  ```

### 2.2 A modern web browser
- Google Chrome, Microsoft Edge, Firefox or Safari (latest version).

### 2.3 Optional
- **Git** (https://git-scm.com), only if you will clone the code from a
  repository instead of receiving a ZIP file.
- **Visual Studio Code** (https://code.visualstudio.com), only if you want to
  view or edit the code.

### 2.4 Network requirement
The computer must be able to reach `https://api.yishoma.com` over the internet.
If a firewall or VPN blocks it, the login and all data screens will fail.

---

## 3. Running the Dashboard Locally (Development Mode)

1. Get the project folder (unzip it, or run
   `git clone <repository-url>`).
2. Open a terminal **inside the project folder** (the one containing
   `package.json`).
3. Install the dependencies. This is needed only once and takes a few
   minutes:

   ```
   npm install
   ```

4. Start the dashboard:

   ```
   npm run dev
   ```

5. Open the address shown in the terminal, normally
   **http://localhost:5173**
6. Sign in with an admin account.

To stop the dashboard, press `Ctrl + C` in the terminal.

---

## 4. Building for Production

To create the optimised files for hosting:

```
npm run build
```

The finished site is created in the `dist/` folder. To preview it locally:

```
npm run preview
```

then open **http://127.0.0.1:4173**.

### Hosting the build
- `dist/` contains only static files (HTML, JS, CSS). It can be hosted on any
  static host or web server such as Vercel, Netlify, Nginx or Apache.
- **Important:** the server must send every URL to `index.html`, otherwise
  refreshing a page such as `/user-management` shows a 404 error.
  - Vercel: already handled by `vercel.json`.
  - Nginx: use `try_files $uri /index.html;`
- The preview server in `vite.config.js` only allows the host
  `dashboard.yishoma.com`. If the dashboard will be served under a different
  domain, update `preview.allowedHosts` in that file.

---

## 5. Available Commands

| Command | Purpose |
|---|---|
| `npm install` | Install all dependencies (first time only) |
| `npm run dev` | Start the development server on port 5173 |
| `npm run build` | Create the production build in `dist/` |
| `npm run preview` | Serve the production build locally on port 4173 |
| `npm run lint` | Check the code for style problems |

---

## 6. Troubleshooting

| Problem | Solution |
|---|---|
| `npm` or `node` is not recognised | Reinstall Node.js, then close and reopen the terminal. |
| Errors during `npm install` about the Node version | Upgrade to Node.js 20.19 or newer. |
| Port 5173 is already in use | Close the other program, or run `npm run dev -- --port 3000`. |
| Login fails with a network error | Check the internet connection and that `https://api.yishoma.com` opens in the browser. |
| "Access denied" at login | The account is not an Admin. Sign in with an Admin account. |
| White page after deployment | Make sure the server redirects all routes to `index.html` (see section 4). |

---

## 7. Notes for the Client

- Dashboard data (users, events, orders, content) lives on the backend server.
  Running the dashboard on a new computer does not copy or change any data.
- No `.env` file or secret key is needed. The only configuration is the API
  address in `src/redux/constants/data/baseUrl.ts`.
- To point the dashboard at a different backend, change that address and
  restart `npm run dev` (or run `npm run build` again for production).
