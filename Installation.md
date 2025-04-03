## 📦 Install Dependencies

Install dependencies for all packages

```bash
npm install
```

> This will install all dependencies for both `ui` (frontend) and `api` (backend) workspaces defined in the Turborepo monorepo.

## 📦  Adding New Packages (UI or API Only)

If you want to add a package **only to the UI or API**, use the `-w` flag to target the correct workspace:

### 👉 Add a package to the UI (Frontend):

```bash
npm install -w ui <package-name>
```

**Example**

```bash
npm install -w ui ky
```

### 👉 Add a package to the API (Backend):

```bash
npm install -w api <package-name>
```

**Example**

```bash
npm install -w api cors
```

> This ensures that the package is installed **only in the specific workspace** and avoids bloating the other parts of the monorepo.
