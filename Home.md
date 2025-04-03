## 🏁 Getting Started

This project is a simple Leave Management System built with React on the Frontend and Express on the backend. It supports filing, viewing, updating, filter, approving and canceling leave requests.

## 📦 Monorepo Setup (Powered by [Turborepo](https://turbo.build/repo/docs))

This project uses [Turborepo](https://turbo.build/repo/docs), a modern tool by Vercel that helps manage multiple apps and packages in a single repository -- also called a **monorepo**

Instead of keeping frontend and backend in two separate repos, we use one repo to contain both.

### Folder Structure

```
leave-management-system/
├── apps/
│   ├── api/     # Express.js backend
│   └── ui/      # React frontend
├── .env.example
├── turbo.json   # Turborepo config
├── package.json
└── ...
```

- `apps/api` - The backend Express server that handles all leave request APIs
- `apps/ui` - The React frontend where users file and manage requests
- `turbo.json` - Tells Turbo how to run scripts across workspaces efficiently

## ♥️ Benefits of Using a Monorepo

- Unified dev workflow - One install, one repo to clone
- Shared scripts - Easily run both frontend and backend with one command
- Scoped installs - Add packages only to the workspace that needs them
- Fast builds - Turbo caches build steps to avoid repeating unnecessary work

## 🚀 How to Work with this Monorepo

### Install everything

```bash
npm install
```

### Run both Frontend and Backend

```bash
npm run dev
```

### Add a package to the backend only:

```bash
npm install -w api <package-name>
```

### Add a package to the frontend only:

```bash
npm install -w ui <package-name>
```

## 🧠 Pro Tip: Workspace Awareness

Each workspace (like `api` and `ui`) has its own:

- `package.json`
- Local dependencies
- Scripts

You can also go inside each folder to run or test things individually if needed.