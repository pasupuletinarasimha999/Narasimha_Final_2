# npm (Node Package Manager) Quick Reference

Default package manager and script runner for Node.js.

---

## 1. Essential CLI Commands (Dev & CI/CD)

| Command | Purpose |
| :--- | :--- |
| `npm -v` / `node -v` | Check installed npm and Node.js versions |
| `npm init` / `npm init -y` | Create `package.json` (`-y` accepts defaults) |
| `npm init --scope=@my-scope` | Initialize a namespaced scoped package |
| `npm install <pkg>` | Install dependency (adds to `dependencies`) |
| `npm install -D <pkg>` | Install dev dependency (adds to `devDependencies`) |
| `npm install <pkg>@1.2.3` | Install a specific version |
| `npm install -g <pkg>` | Install package globally |
| `npm ci` | **CI/CD clean install**: deletes `node_modules` and installs exact `package-lock.json` versions |
| `npm update [<pkg>]` | Update package(s) within SemVer ranges |
| `npm uninstall <pkg>` | Remove package and update `package.json` |
| `npm outdated` / `npm ls` | Check outdated packages / inspect dependency tree |
| `npm test` | Run `scripts.test` |
| `npm run <script>` | Run custom script from `package.json` |
| `npx <cmd>` | Execute local/remote package binary without global install (e.g., `npx eslint .`) |
| `npm audit` / `npm audit fix` | Scan for vulnerabilities / auto-apply compatible fixes |
| `npm version patch\|minor\|major` | Bump SemVer version in `package.json` & create Git tag |
| `npm login` / `npm publish` / `npm pack` | Authenticate, publish to registry, or create local `.tgz` tarball |
| `npm config get cache` / `npm cache clean --force` | View cache path / clear corrupted cache |

---

## 2. `npm install` vs `npm ci`

| Aspect | `npm install` | `npm ci` |
| :--- | :--- | :--- |
| **Source of truth** | `package.json` (updates `package-lock.json`) | `package-lock.json` strictly (fails if out of sync) |
| **`node_modules`** | Updates incrementally | Deletes and recreates cleanly |
| **Best for** | Local development / adding packages | CI/CD pipelines & Docker builds (faster, deterministic) |

---

## 3. Core Files & Dependency Types

- **`package.json`**: Project metadata, scripts, and SemVer ranges (`^1.2.3` allows minor/patch updates; `~1.2.3` allows patch updates; `1.2.3` pins exact).
- **`package-lock.json`**: Locks exact resolved versions, URLs, and integrity hashes across environments.
- **`node_modules/`**: Installed package tree (never commit to Git).
- **Dependency Sections**:
  - `dependencies`: Required at runtime in production.
  - `devDependencies`: Needed only during dev/build/test (linters, bundlers, Mocha/Jest).
  - `peerDependencies`: Declares host compatibility (e.g., `"react": "^18.0.0"`).

### Scripts, Workspaces & Environment Variables

```json
{
  "name": "my-app",
  "version": "1.0.0",
  "workspaces": ["packages/*"],
  "scripts": {
    "start": "node app.js",
    "build": "tsc",
    "test": "jest"
  }
}
```

Use `dotenv` (`npm install dotenv`) to load `.env` locally:

```javascript
require('dotenv').config();
const dbUrl = process.env.DATABASE_URL;
```

---

## 4. `.npmrc` & Custom / Private Registries

Configuration lookup precedence: **Project** (`<root>/.npmrc`) -> **User** (`~/.npmrc` or `%USERPROFILE%\.npmrc`) -> **Global**.

```bash
npm config set registry https://npm.pkg.github.com/
npm config set cache /path/to/custom/npm-cache
npm config set proxy http://proxy.example.com:8080
npm config set https-proxy http://proxy.example.com:8080
```

Example `.npmrc` for scoped private registries and token auth:

```ini
registry=https://registry.npmjs.org/
@my-scope:registry=https://custom-registry.example.com/
//custom-registry.example.com/:_authToken=${NPM_TOKEN}
```

> For multiple environments, maintain `.npmrc.dev` / `.npmrc.prod` or inject `NPM_TOKEN` via CI/CD secrets.

---

## 5. Docker Integration (Production Multi-Stage Example)

```dockerfile
FROM node:20-alpine AS build
WORKDIR /usr/src/app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine
WORKDIR /usr/src/app
ENV NODE_ENV=production
COPY package*.json ./
RUN npm ci --omit=dev
COPY --from=build /usr/src/app/dist ./dist
EXPOSE 8080
CMD ["node", "dist/app.js"]
```

---

## 6. Managing Node.js Versions (`nvm`)

Use `nvm` (Linux/macOS) or `nvm-windows` with a `.nvmrc` file in the repo root:

```bash
nvm install 20
nvm use 20
```
