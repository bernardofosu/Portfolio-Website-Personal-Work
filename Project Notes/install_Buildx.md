# 🐳 Docker Image Naming & Buildx Notes

---

## 📛 Image Naming Rules

Because your image name contained uppercase letters (`Nginx` / `NoNginx`), Docker refused it.

**Docker image repository names must be lowercase** and only use `[a-z0-9][._-]`.

### ✅ Correct Examples

```bash
# simple
docker build -t multistage-nonginx:latest -f Dockerfile-singlestage .

# with namespace/repo:tag
docker build -t bofosu/portfolio:nonginx -f Dockerfile-singlestage .
```

### ❌ Invalid Examples

* Any uppercase letters
* Spaces in names

### Quick Rules

* ✅ Allowed: `myrepo`, `my-repo`, `my.repo`, `my_repo`, with optional `:tag`
* ❌ Not allowed: uppercase letters or spaces

---

## ⚠️ Legacy Builder Warning

That message:

```
DEPRECATED: The legacy builder is deprecated and will be removed in a future release.
```

means Docker is telling you to use **BuildKit** (via `buildx`).

You can enable it with:

```bash
export DOCKER_BUILDKIT=1
```

(or add it to `~/.bashrc` / `~/.zshrc` to persist).

---

## 🔨 Installing Docker Buildx

### 1. Check if already available (Docker 19.03+)

```bash
docker buildx version
```

* If version shows → already bundled ✅
* If *unknown command* → install manually

### 2. Manual Install (Linux/Ubuntu)

```bash
mkdir -p ~/.docker/cli-plugins/
curl -SL https://github.com/docker/buildx/releases/latest/download/buildx-linux-amd64 -o ~/.docker/cli-plugins/docker-buildx
chmod +x ~/.docker/cli-plugins/docker-buildx
```

Verify:

```bash
docker buildx version
```

### 3. Optional: Set Buildx as Default

```bash
docker buildx create --use
docker buildx inspect --bootstrap
```

---

## 🚀 Usage

Instead of:

```bash
docker build .
```

Use:

```bash
docker buildx build .
```

This enables multi-platform builds and uses the modern builder.

---

💡 Do you want me to also add how to install it via **apt** (`docker-ce-plugin-buildx`) so it updates automatically with Docker?
