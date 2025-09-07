# 🐳 Practical Playbook: Shrinking Docker Images

Here’s a battle-tested set of strategies to reduce Docker image size without sacrificing functionality or security.

---

## 1️⃣ Split Dev vs Prod Dependencies

🎯 **Goal:** Don’t ship toolchains and test-only stuff to production.

### 📦 Package Managers

**Debian/Ubuntu:**

```dockerfile
RUN apt-get update \
  && apt-get install -y --no-install-recommends curl \
  && rm -rf /var/lib/apt/lists/*
```

* Use `--no-install-recommends`.
* Always clean `/var/lib/apt/lists/*` in the same layer.

**Node.js:**

```dockerfile
ENV NODE_ENV=production
RUN npm ci --only=production
```

* Move dev tooling to `devDependencies`.
* Install only production deps.

**Python:**

* Split requirements: `base.txt`, `dev.txt`.
* Install only base in runtime.

**Java:**

* Build in one stage (Maven/Gradle).
* Copy only the JAR/WAR to runtime.

### 🗂️ .dockerignore (huge impact)

```
.git
node_modules
target
venv
tests
docs
*.md
```

---

## 2️⃣ Use Smaller Base Images

### 🏗️ When to choose what:

* **Slim (Debian/Bookworm slim)**
  ✅ Best default: glibc-based, widely compatible, smaller than full Debian/Ubuntu.

  👉 Examples: `python:3.12-slim`, `openjdk:17-jdk-slim`, `node:20-slim`

* **Alpine (musl libc)**
  ✅ Tiny footprint, great for languages without glibc deps.
  ⚠️ Native extensions may need patching.

  👉 Examples: `node:20-alpine`, `golang:1.22-alpine`

* **Distroless (no shell/pkg mgr)**
  ✅ Minimal attack surface, very small.
  ⚠️ Debugging harder; use only when stable.

  👉 Examples: `gcr.io/distroless/java17`, `gcr.io/distroless/nodejs20`

* **Scratch**
  ✅ Smallest possible.
  ⚠️ No shell/certs; only for static binaries.

  👉 Example: Go static builds.

**Rule of thumb:** Start with \*-slim → try Alpine if compatible → Distroless for production hardening.

---

## 3️⃣ Multi-Stage Builds (Your Best Lever)

⚡ **Pattern:** Build heavy → Run light.

Example (Ubuntu → Ubuntu):

```dockerfile
# Stage 1: build
FROM ubuntu:22.04 AS build
RUN apt-get update && apt-get install -y default-jdk maven ca-certificates curl \
 && rm -rf /var/lib/apt/lists/*
WORKDIR /usr/src/app
COPY pom.xml ./
RUN mvn -q -DskipTests dependency:go-offline
COPY src ./src
RUN mvn -q -DskipTests package   # -> /usr/src/app/target/app.war

# Stage 2: runtime
FROM openjdk:17-jdk-slim
WORKDIR /app
COPY --from=build /usr/src/app/target/app.war /app/app.war
EXPOSE 8080
CMD ["java","-jar","/app/app.war"]
```

✅ Copy lockfiles first → cache deps.
✅ Remove archives/tools in same `RUN`.
✅ Final image = no compilers or caches.

---

## 4️⃣ Use Purpose-Built Server Images

If your app runs on a known server, start from its official minimal image:

* **Tomcat:** `tomcat:9.0-jdk17-temurin-slim`

  ```dockerfile
  COPY app.war /usr/local/tomcat/webapps/ROOT.war
  ```

* **Nginx:** `nginx:alpine`

  ```dockerfile
  COPY dist/ /usr/share/nginx/html
  ```

* **Caddy:** `caddy:alpine`

* **Node.js:** SSR → `node:20-slim`; Static → build then serve from `nginx:alpine`.

---

## 5️⃣ Extra Size Savers (Quick Wins)

* 🔄 **Minimize layers:** Combine commands with `&&`.
* 📌 **Pin versions:** Reproducible builds, less bloat.
* 🧹 **Remove build tools:** Or keep them only in build stage.
* 👤 **Use --chown:** Avoid extra chown layers:

  ```dockerfile
  COPY --chown=app:app dist/ /srv/app/
  ```

---

## 6️⃣ Language-Specific Tricks

* **Java:** `jlink`/`jreleaser` for custom JRE; Distroless Java.
* **Node.js:** `npm ci` > `npm install`; prune dev deps; `pnpm` for smaller installs.
* **Python:** Wheels + `--no-cache-dir`:

  ```dockerfile
  RUN pip install -r requirements.txt --no-cache-dir
  ```

---

## 📊 Simple Before/After Demo

* **Single-stage Ubuntu (build + toolchains + runtime):** \~700–1000 MB
* **Multi-stage slim runtime (no toolchains):** \~200–400 MB
* **Distroless runtime (where possible):** \~20–40% smaller & fewer CVEs

---

✨ Follow these patterns and you’ll ship faster, lighter, and more secure containers!
