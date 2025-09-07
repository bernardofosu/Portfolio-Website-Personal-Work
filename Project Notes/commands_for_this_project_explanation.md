# 📦 Node.js Docker Build Variations Explained

---

## 1️⃣ Full Node Image

```dockerfile
FROM node:latest
```

➡️ Use the latest official Node.js image (biggest, includes full Debian/Ubuntu OS).

```dockerfile
WORKDIR /app
```

➡️ Set `/app` as the working directory inside the container. All future commands run here.

```dockerfile
COPY package*.json ./
```

➡️ Copy `package.json` and `package-lock.json` first.
This allows Docker to cache dependency installs if only code changes.

```dockerfile
RUN npm install
```

➡️ Install dependencies defined in `package.json`.

```dockerfile
COPY . .
```

➡️ Copy the rest of your application code into the container.

```dockerfile
RUN npm run build
```

➡️ Run the build step (transpile or create optimized static assets).

```dockerfile
EXPOSE 3000
```

➡️ Document that the app listens on port 3000.

```dockerfile
CMD ["npm", "run", "start"]
```

➡️ Run the `start` script from `package.json` as the container’s main process.

```sh
docker build -t node-image -f Dockerfile-SingleStage .
```

➡️ Build the image with the tag `node-image` using the file `Dockerfile-SingleStage`.

```sh
docker run -d -p 3000:3000 node-image
```

➡️ Run the container in detached mode (`-d`), map port 3000 on host to 3000 in container.

---

## 2️⃣ Slim Image

```dockerfile
FROM node:slim
```

➡️ Same as above but based on Debian Slim → smaller than `node:latest`.

⚠️ Still heavier than Alpine but safer compatibility with native libraries.

---

## 3️⃣ Alpine Image

```dockerfile
FROM node:alpine
```

➡️ Super small base (Alpine Linux). Good for final builds, minimal attack surface.
⚠️ Some native libraries may be missing — need to install manually if required.

---

## 4️⃣ Multi-Stage Build with `serve`

```dockerfile
FROM node:alpine AS build
```

➡️ First stage: use Node Alpine to build the project. `AS build` gives this stage a name.

```dockerfile
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build
```

➡️ Install dependencies and build into `/app/build`.

```dockerfile
FROM node:alpine AS production
```

➡️ Second stage: fresh image with only runtime dependencies.

```dockerfile
WORKDIR /app
COPY --from=build /app/build ./build
```

➡️ Copy just the build artifacts from stage 1 into stage 2.

```dockerfile
RUN npm install -g serve
```

➡️ Install `serve` globally so it can serve static files.

```dockerfile
EXPOSE 3000
CMD ["serve", "-s", "build", "-l", "3000"]
```

➡️ Serve the built React app from `/build` on port 3000.

---

## 5️⃣ Multi-Stage Build with Nginx

```dockerfile
FROM node:alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci --production
COPY . .
RUN npm run build
```

➡️ Build the React app using Node Alpine.
`npm ci --production` installs only production dependencies (faster, reproducible).

```dockerfile
FROM nginx:alpine
RUN rm -rf /usr/share/nginx/html/*
```

➡️ Start from Nginx Alpine image. Clear default web root.

```dockerfile
COPY --from=build /app/build /usr/share/nginx/html
```

➡️ Copy built static files into Nginx’s web root. Nginx will serve them directly.

```sh
docker build -t multistage-withnginx:latest -f Dockerfile-SingleStage .
```

➡️ Build the image tagged `multistage-withnginx`.

---

## ✅ Key Differences

* **node\:latest** → easiest, heaviest.
* **node\:slim** → smaller, still glibc-based.
* **node\:alpine** → very small, best for multi-stage.
* **Multi-stage + serve** → simple Node-based static server.
* **Multi-stage + nginx\:alpine** → smallest + fastest for production.

---

## 🔎 What `npm run build` Really Does

It runs the `build` script from `package.json`. Behavior depends on project type:

### 📂 Common Cases

1. **Frontend frameworks (React, Angular, Vue, Next.js)**

   * Compiles/transpiles TS/JSX → plain JS.
   * Bundles/minifies assets.
   * Output: `/build`, `/dist`, or `.next` folder.

2. **TypeScript backends (Node.js + TS)**

   * Calls `tsc` to transpile `.ts` → `.js`.
   * Output: `dist/` or `build/` folder.

3. **Plain Node.js apps (JS only)**

   * May do nothing, or bundle with `webpack`.
   * Often not required at all.

---

## 🖥️ Cross-Language Comparison

* **Java / .NET** → `mvn package`, `dotnet build`

  * Compiles source to bytecode (JAR/WAR, DLL/EXE).

* **JS / TS** → `npm run build`

  * Transpiles TS → JS, bundles/minifies for frontend.
  * Output = optimized assets ready to run.

* **Python** → `pip install .`

  * Packages source into wheels/tarballs.
  * No real compile step, just packaging.

---

## ⚡ Bottom Line

* **Frontend (React/Angular/Vue)** → `npm run build` = packaging/bundling static files.
* **TypeScript backend** → `npm run build` = compilation step.
* **Plain Node.js** → usually no build needed.

👉 In Dockerfiles:

* Frontend projects: run build, then copy `/build` or `/dist` to Nginx.
* Backend TS projects: compile TS → JS.
* Plain JS APIs: skip build, just `npm install` + `npm start`.
