# Phase 1: Scaffolding & Configuration — Terminal Commands

Run these commands from the project root: **`/Users/monishbalusu/FSD project`**

---

## 1. Navigate to project root

```bash
cd "/Users/monishbalusu/FSD project"
```

---

## 2. Create directory structure

```bash
# Server structure
mkdir -p server/config server/controllers server/middleware server/models server/routes server/uploads

# Client will be created by Vite in step 3; then add subdirs
```

---

## 3. Scaffold React (Vite) client

```bash
npm create vite@latest client -- --template react
```

*(When prompted for package name, use default or type `client`. Choose JavaScript if asked.)*

---

## 4. Create client `src` subdirectories

```bash
mkdir -p client/src/components client/src/pages client/src/context client/src/hooks
```

---

## 5. Initialize server `package.json`

```bash
cd server && npm init -y && cd ..
```

---

## 6. Install client dependencies

```bash
cd client
npm install react-router-dom axios lucide-react
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
cd ..
```

---

## 7. Install server dependencies

```bash
cd server
npm install express mongoose jsonwebtoken bcryptjs multer dotenv cors
cd ..
```

---

## 8. Install dev tools (ESLint, Prettier)

```bash
# Client
cd client && npm install -D eslint prettier eslint-plugin-react eslint-plugin-react-hooks eslint-plugin-react-refresh && cd ..

# Server
cd server && npm install -D eslint prettier && cd ..
```

---

## 9. Optional: root-level scripts (monorepo-style)

From project root, you can add a root `package.json` for convenience:

```bash
npm init -y
```

Then edit `package.json` to add scripts (or do this in Phase 2 when we add code):

- `"client": "cd client && npm run dev"`
- `"server": "cd server && node server.js"`
- `"install:all": "npm install && cd client && npm install && cd ../server && npm install"`

---

## Summary checklist

- [ ] `client/` created (Vite React app)
- [ ] `client/src/{components,pages,context,hooks}` created
- [ ] `server/{config,controllers,middleware,models,routes,uploads}` created
- [ ] Client deps: react-router-dom, axios, lucide-react, tailwind (dev)
- [ ] Server deps: express, mongoose, jsonwebtoken, bcryptjs, multer, dotenv, cors
- [ ] ESLint & Prettier in both client and server

---

**Next:** After you run these and confirm, we’ll add **Phase 1 files**: `.gitignore`, root/client/server `package.json` (if needed), and `README.md` with setup instructions. No application code until you confirm Phase 1 is done.
