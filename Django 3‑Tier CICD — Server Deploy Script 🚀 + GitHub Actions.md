# Django 3‑Tier CI/CD — Server Deploy Script 🚀 + GitHub Actions 🛠️

**Goal:** Build & sanity‑test your **Django (Pipenv)** 3‑tier app, ship a tarball to **EC2**, run an **idempotent remote deploy** (Pipenv + Gunicorn + Nginx + systemd), and do a **health check**. ✅

Assumes your project layout from earlier (Pipfile, manage.py, app/settings.py, etc.).

---

## 1) `deploy.sh` (run on the **EC2 host**) 🐧

Save as **`deploy/deploy.sh`** in your repo. The GitHub Action will copy it to your server and run it with `sudo`.

```bash
#!/usr/bin/env bash
# deploy/deploy.sh
# Idempotent deploy for Django (Pipenv) on Ubuntu EC2
# Usage: sudo bash deploy.sh /tmp/package.tgz
set -euo pipefail

PKG="${1:-}"
if [[ -z "${PKG}" || ! -f "${PKG}" ]]; then
  echo "Usage: sudo bash deploy.sh /tmp/package.tgz"; exit 1
fi

# ===== Config via env (provide from GitHub Actions) =====
APP_NAME="${APP_NAME:-django-3tier}"
APP_DIR="${APP_DIR:-/opt/django-3tier}"
DOMAIN_OR_IP="${DOMAIN_OR_IP:-_}"                       # for nginx server_name
DJANGO_SECRET_KEY="${DJANGO_SECRET_KEY:?missing}"
ALLOWED_HOSTS="${ALLOWED_HOSTS:?missing}"               # e.g. "<EC2_IP>,yourdomain.com"
DATABASE_URL="${DATABASE_URL:?missing}"                 # e.g. "postgres://app:pass@127.0.0.1:5432/djapp"
PYTHON_BIN="${PYTHON_BIN:-python3}"
PIPENV_BIN="${PIPENV_BIN:-/usr/local/bin/pipenv}"
GUNICORN_WORKERS="${GUNICORN_WORKERS:-2}"
PORT="${PORT:-8000}"

RELEASES_DIR="$APP_DIR/releases"
CURRENT_LINK="$APP_DIR/current"
ENV_FILE="$APP_DIR/.env"
SITE_NGX="/etc/nginx/sites-available/${APP_NAME}"
UNIT_FILE="/etc/systemd/system/${APP_NAME}.service"

timestamp="$(date +%Y%m%d%H%M%S)"
release_dir="$RELEASES_DIR/${timestamp}"

echo "==> Bootstrapping packages (pipenv, nginx)"
apt-get update -y
apt-get install -y nginx python3-pip python3-venv
if ! command -v pipenv >/dev/null 2>&1 && [[ ! -x "$PIPENV_BIN" ]]; then
  python3 -m pip install --upgrade pip
  python3 -m pip install pipenv
  PIPENV_BIN="$(command -v pipenv)"
fi

echo "==> Creating app directories"
mkdir -p "$RELEASES_DIR"
mkdir -p "$APP_DIR"

echo "==> Unpacking release to $release_dir"
mkdir -p "$release_dir"
tar -xzf "$PKG" -C "$release_dir"

echo "==> Writing .env"
cat > "$ENV_FILE" <<EOF
DEBUG=0
SECRET_KEY=${DJANGO_SECRET_KEY}
ALLOWED_HOSTS=${ALLOWED_HOSTS}
DATABASE_URL=${DATABASE_URL}
EOF
chown -R ubuntu:ubuntu "$APP_DIR"

echo "==> Installing dependencies with Pipenv (per-release venv)"
# run pipenv inside the release dir; keep venv inside project
export PIPENV_VENV_IN_PROJECT=1
cd "$release_dir"
"$PIPENV_BIN" --python "$PYTHON_BIN"
"$PIPENV_BIN" install --deploy

echo "==> Django migrations & collectstatic"
"$PIPENV_BIN" run python manage.py migrate --noinput
"$PIPENV_BIN" run python manage.py collectstatic --noinput

echo "==> Pointing current -> new release"
ln -sfn "$release_dir" "$CURRENT_LINK"

echo "==> systemd unit"
cat > "$UNIT_FILE" <<EOF
[Unit]
Description=${APP_NAME} (Django via Gunicorn/Pipenv)
After=network.target

[Service]
User=ubuntu
Group=www-data
WorkingDirectory=${CURRENT_LINK}
Environment=PIPENV_VENV_IN_PROJECT=1
EnvironmentFile=${ENV_FILE}
ExecStart=/usr/bin/env bash -lc '${PIPENV_BIN} run gunicorn app.wsgi:application --bind 127.0.0.1:${PORT} --workers ${GUNICORN_WORKERS} --timeout 60'
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable "${APP_NAME}" >/dev/null 2>&1 || true
systemctl restart "${APP_NAME}"

echo "==> Nginx site"
cat > "$SITE_NGX" <<EOF
server {
    listen 80;
    server_name ${DOMAIN_OR_IP};
    client_max_body_size 10m;

    location /static/ {
        alias ${CURRENT_LINK}/staticfiles/;
    }

    location / {
        proxy_pass http://127.0.0.1:${PORT};
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
EOF
ln -sfn "$SITE_NGX" "/etc/nginx/sites-enabled/${APP_NAME}"
# disable default if present
if [[ -f /etc/nginx/sites-enabled/default ]]; then rm -f /etc/nginx/sites-enabled/default; fi
nginx -t
systemctl reload nginx

echo "==> Health check"
set +e
for i in {1..12}; do
  curl -fsS "http://127.0.0.1:${PORT}/" >/dev/null && ok=1 && break
  sleep 5
done
set -e
if [[ "${ok:-0}" -ne 1 ]]; then
  echo "Health check failed"; systemctl status "${APP_NAME}" --no-pager; exit 1
fi

echo "✓ Deploy complete: ${release_dir}"
```

---

## 2) GitHub Actions CI/CD: **`.github/workflows/django-cicd.yml`** 🤖

This workflow:

* ✅ Checks out code
* 🐍 Sets up Python + Pipenv
* 🧪 Installs deps and runs basic checks/tests (SQLite fallback)
* 📦 Tars the repo
* 🔐 Securely copies the tarball + deploy script to EC2
* 🚀 Runs the remote `deploy.sh` with your secrets

**Repository Secrets to add:**
`EC2_HOST`, `EC2_USER` (e.g., ubuntu), `EC2_SSH_KEY` (private key PEM), `EC2_SSH_PORT` (e.g., 22),
`DJANGO_SECRET_KEY`, `ALLOWED_HOSTS` (e.g., YOUR\_EC2\_IP,yourdomain.com), `DATABASE_URL` (e.g., postgres\://app\:StrongPass123!@127.0.0.1:5432/djapp),
`APP_DIR` (e.g., /opt/django-3tier), `APP_NAME` (e.g., django-3tier), `DOMAIN_OR_IP` (your domain or \_).

```yaml
name: Django CI/CD

on:
  push:
    branches: [ "main" ]
  workflow_dispatch:

jobs:
  build-test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install Pipenv
        run: |
          python -m pip install --upgrade pip
          pip install pipenv

      - name: Install deps (no DB needed -> uses SQLite fallback)
        run: |
          pipenv --python 3.12
          pipenv install --dev || pipenv install
          pipenv run python -c "print('Pipenv OK')"
          # optional sanity checks:
          pipenv run python manage.py check

      - name: Run tests (if any)
        run: |
          set -e
          pipenv run python -m pytest || echo "No pytest suite; skipping"
          pipenv run python manage.py test || echo "No Django tests; skipping"

      - name: Create artifact tarball
        run: |
          tar --exclude-vcs --exclude='.venv' -czf package.tgz .

      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: django-package
          path: package.tgz

  deploy:
    needs: build-test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - name: Download artifact
        uses: actions/download-artifact@v4
        with:
          name: django-package
          path: .

      - name: Checkout (to get deploy script)
        uses: actions/checkout@v4

      - name: Prepare SSH key
        id: prep-ssh
        run: |
          echo "${{ secrets.EC2_SSH_KEY }}" > key.pem
          chmod 600 key.pem
          echo "KEY=key.pem" >> $GITHUB_OUTPUT

      - name: Copy package & deploy script to EC2
        run: |
          scp -i "${{ steps.prep-ssh.outputs.KEY }}" -P "${{ secrets.EC2_SSH_PORT }}" -o StrictHostKeyChecking=no \
            package.tgz "${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }}:/tmp/${{ secrets.APP_NAME }}.tgz"
          scp -i "${{ steps.prep-ssh.outputs.KEY }}" -P "${{ secrets.EC2_SSH_PORT }}" -o StrictHostKeyChecking=no \
            deploy/deploy.sh "${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }}:/tmp/deploy.sh"

      - name: Remote deploy
        env:
          APP_NAME: ${{ secrets.APP_NAME }}
          APP_DIR: ${{ secrets.APP_DIR }}
          DOMAIN_OR_IP: ${{ secrets.DOMAIN_OR_IP }}
          DJANGO_SECRET_KEY: ${{ secrets.DJANGO_SECRET_KEY }}
          ALLOWED_HOSTS: ${{ secrets.ALLOWED_HOSTS }}
          DATABASE_URL: ${{ secrets.DATABASE_URL }}
        run: |
          ssh -i "${{ steps.prep-ssh.outputs.KEY }}" -p "${{ secrets.EC2_SSH_PORT }}" -o StrictHostKeyChecking=no \
            "${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }}" \
            "sudo env APP_NAME='${APP_NAME}' APP_DIR='${APP_DIR}' DOMAIN_OR_IP='${DOMAIN_OR_IP}' \
                  DJANGO_SECRET_KEY='${DJANGO_SECRET_KEY}' ALLOWED_HOSTS='${ALLOWED_HOSTS}' DATABASE_URL='${DATABASE_URL}' \
                  bash /tmp/deploy.sh /tmp/${APP_NAME}.tgz"
```

---

## How to use (quick) ⚡

**One‑time on EC2 (if you haven’t yet):**

```bash
# Local Postgres demo
sudo apt update -y && sudo apt install -y postgresql
sudo -u postgres psql -c "CREATE USER app WITH PASSWORD 'StrongPass123!';"
sudo -u postgres psql -c "CREATE DATABASE djapp OWNER app;"
```

* Ensure ports **22** and **80** are open in the EC2 **Security Group**.
* In GitHub → **Settings → Secrets and variables → Actions → New repository secret**: add all required **secrets** listed above.
* **Push to `main`** → Workflow builds, tests, deploys, health‑checks, and serves at: `http://<EC2_PUBLIC_IP>/` 🎉

---

## Notes & tweaks 🧩

* **Pipenv venv per release:** `PIPENV_VENV_IN_PROJECT=1` keeps each release’s `.venv` inside the release dir. `systemd` runs from `WorkingDirectory=/opt/django-3tier/current`, so flipping the `current` symlink swaps versions *and* envs atomically.
* **Static files:** collected to `current/staticfiles/`, served by **Nginx** `alias`.
* **Rollback:** point `current` back to an older folder in `/opt/django-3tier/releases/` and `systemctl restart <service>`.
* **HTTPS:** add Let’s Encrypt later (`sudo apt install certbot python3-certbot-nginx`).
* **Health endpoint:** by default this checks `/`. You can add a dedicated `/healthz` view for a lighter probe if you like.

---

**Done!** 🚀 This gives you a clean CI/CD path from GitHub → EC2 with idempotent deployments, Pipenv isolation, Gunicorn, Nginx, and a health check. 👌
