# 3‑Tier Django App (UI ➜ API ➜ DB) — Run Locally & on AWS EC2 🐍⚙️🗄️

**Stack:** Django 5 + Gunicorn, PostgreSQL (notes for MySQL), simple HTML template + minimal JSON API.

---

## 0) You’ll end up with 🎯

* **Frontend (Templates):** simple HTML page to list/add items 🧑‍🎨
* **Backend (Django):** views for HTML + JSON API (`/api/items/`) 🧠
* **DB:** Postgres table `items` 🗃️
* **Local:** run with Docker Postgres 🐳
* **EC2:** deploy with **Gunicorn + Nginx + systemd** ☁️

---

## 1) Project layout 🧱

```
django-3tier/
├─ .env
├─ requirements.txt
├─ manage.py
├─ app/                      # Django project
│  ├─ __init__.py
│  ├─ settings.py
│  ├─ urls.py
│  └─ wsgi.py
└─ items/                    # Django app
   ├─ __init__.py
   ├─ admin.py
   ├─ apps.py
   ├─ migrations/
   ├─ models.py
   ├─ urls.py
   ├─ views.py
   └─ templates/
      └─ items/
         └─ index.html
```

---

## 2) Initialize project 🚀

```bash
mkdir django-3tier && cd django-3tier
python -m venv .venv && source .venv/bin/activate    # Windows: .venv\Scripts\activate
pip install --upgrade pip

# files
cat > requirements.txt << 'EOF'
Django==5.0.7
psycopg2-binary==2.9.9
python-dotenv==1.0.1
gunicorn==22.0.0
# If using MySQL instead of Postgres:
# mysqlclient==2.2.4
EOF

pip install -r requirements.txt

django-admin startproject app .
python manage.py startapp items
```

---

## 3) Minimal code ✨

### a) `.env` (dev defaults) 🧩

```
DEBUG=1
SECRET_KEY=change-this-in-prod
ALLOWED_HOSTS=127.0.0.1,localhost
DATABASE_URL=postgres://postgres:postgres@127.0.0.1:5432/djapp
```

### b) `app/settings.py` ⚙️

```python
import os
from pathlib import Path
from dotenv import load_dotenv
import urllib.parse as urlparse

BASE_DIR = Path(__file__).resolve().parent.parent
load_dotenv(BASE_DIR / ".env")

DEBUG = os.getenv("DEBUG", "0") == "1"
SECRET_KEY = os.getenv("SECRET_KEY", "insecure")
ALLOWED_HOSTS = os.getenv("ALLOWED_HOSTS", "").split(",")

INSTALLED_APPS = [
    "django.contrib.admin", "django.contrib.auth", "django.contrib.contenttypes",
    "django.contrib.sessions", "django.contrib.messages", "django.contrib.staticfiles",
    "items",
]

MIDDLEWARE = [
    "django.middleware.security.SecurityMiddleware",
    "django.contrib.sessions.middleware.SessionMiddleware",
    "django.middleware.common.CommonMiddleware",
    "django.middleware.csrf.CsrfViewMiddleware",
    "django.contrib.auth.middleware.AuthenticationMiddleware",
    "django.contrib.messages.middleware.MessageMiddleware",
    "django.middleware.clickjacking.XFrameOptionsMiddleware",
]

ROOT_URLCONF = "app.urls"
TEMPLATES = [{
    "BACKEND": "django.template.backends.django.DjangoTemplates",
    "DIRS": [BASE_DIR / "templates"],  # optional global templates dir
    "APP_DIRS": True,
    "OPTIONS": {"context_processors": [
        "django.template.context_processors.debug",
        "django.template.context_processors.request",
        "django.contrib.auth.context_processors.auth",
        "django.contrib.messages.context_processors.messages",
    ]},
}]
WSGI_APPLICATION = "app.wsgi.application"

# --- DATABASE (from DATABASE_URL) ---
# Example: postgres://user:pass@host:5432/dbname
db_url = os.getenv("DATABASE_URL", "")
if db_url:
    parsed = urlparse.urlparse(db_url)
    ENGINE = "django.db.backends.postgresql"
    if parsed.scheme.startswith("mysql"):
        ENGINE = "django.db.backends.mysql"
    DATABASES = {
        "default": {
            "ENGINE": ENGINE,
            "NAME": parsed.path.lstrip("/"),
            "USER": parsed.username,
            "PASSWORD": parsed.password,
            "HOST": parsed.hostname,
            "PORT": parsed.port or "",
        }
    }
else:
    # fallback sqlite
    DATABASES = {"default": {"ENGINE": "django.db.backends.sqlite3", "NAME": BASE_DIR / "db.sqlite3"}}

# --- STATIC ---
STATIC_URL = "/static/"
STATIC_ROOT = BASE_DIR / "staticfiles"

# --- SECURITY defaults (tighten in prod) ---
CSRF_TRUSTED_ORIGINS = [f"http://{h}" for h in ALLOWED_HOSTS if h] + [f"https://{h}" for h in ALLOWED_HOSTS if h]
```

### c) `app/urls.py` 🛣️

```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path("admin/", admin.site.urls),
    path("", include("items.urls")),
]
```

### d) `items/models.py` 🗄️

```python
from django.db import models

class Item(models.Model):
    title = models.CharField(max_length=200)
    done = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return self.title
```

### e) `items/admin.py` 🧰

```python
from django.contrib import admin
from .models import Item
admin.site.register(Item)
```

### f) `items/views.py` 🧠

```python
from django.shortcuts import render
from django.http import JsonResponse, HttpResponseBadRequest, HttpResponseNotFound
from django.views.decorators.http import require_http_methods
from django.views.decorators.csrf import csrf_exempt
import json
from .models import Item

def index(request):
    return render(request, "items/index.html")

def list_items(_):
    data = list(Item.objects.order_by("-id").values())
    return JsonResponse(data, safe=False)

@csrf_exempt
@require_http_methods(["POST"])
def create_item(request):
    try:
        body = json.loads(request.body or "{}")
    except json.JSONDecodeError:
        return HttpResponseBadRequest("Invalid JSON")
    title = (body.get("title") or "").strip()
    if not title:
        return HttpResponseBadRequest("title required")
    it = Item.objects.create(title=title)
    return JsonResponse({"id": it.id, "title": it.title, "done": it.done, "created_at": it.created_at})

@csrf_exempt
@require_http_methods(["PUT"])
def update_item(request, item_id: int):
    try:
        it = Item.objects.get(pk=item_id)
    except Item.DoesNotExist:
        return HttpResponseNotFound("not found")
    try:
        body = json.loads(request.body or "{}")
    except json.JSONDecodeError:
        return HttpResponseBadRequest("Invalid JSON")
    title = body.get("title")
    done = body.get("done")
    if title is not None:
        it.title = title
    if done is not None:
        it.done = bool(done)
    it.save()
    return JsonResponse({"id": it.id, "title": it.title, "done": it.done, "created_at": it.created_at})

@csrf_exempt
@require_http_methods(["DELETE"])
def delete_item(_, item_id: int):
    Item.objects.filter(pk=item_id).delete()
    return JsonResponse({}, status=204, safe=False)
```

### g) `items/urls.py` 🧭

```python
from django.urls import path
from . import views

urlpatterns = [
    path("", views.index, name="home"),
    path("api/items/", views.list_items, name="list_items"),
    path("api/items/create/", views.create_item, name="create_item"),
    path("api/items/<int:item_id>/", views.update_item, name="update_item"),
    path("api/items/<int:item_id>/delete/", views.delete_item, name="delete_item"),
]
```

### h) `items/templates/items/index.html` 🧑‍🎨

```html
<!doctype html>
<html>
<head>
  <meta charset="utf-8"/>
  <title>Django 3-Tier Demo</title>
  <style>body{font-family:system-ui;margin:2rem} li{margin:.25rem 0}</style>
</head>
<body>
  <h1>Items</h1>
  <form id="f">
    <input id="title" placeholder="New item title" required />
    <button>Add</button>
  </form>
  <ul id="list"></ul>

<script>
async function load(){
  const res = await fetch("/api/items/");
  const data = await res.json();
  const ul = document.getElementById("list"); ul.innerHTML = "";
  data.forEach(x=>{
    const li=document.createElement("li");
    li.innerHTML = `
      <input type="checkbox" ${x.done ? "checked": ""} data-id="${x.id}" class="chk">
      <input value="${x.title}" data-id="${x.id}" class="ttl">
      <button data-id="${x.id}" class="del">Delete</button>
    `;
    ul.appendChild(li);
  });
}

document.getElementById("f").addEventListener("submit", async e=>{
  e.preventDefault();
  const title=document.getElementById("title").value.trim();
  if(!title) return;
  await fetch("/api/items/create/", {method:"POST", headers:{"Content-Type":"application/json"}, body:JSON.stringify({title})});
  document.getElementById("title").value=""; load();
});

document.getElementById("list").addEventListener("click", async e=>{
  if(e.target.className==="del"){ const id=e.target.dataset.id;
    await fetch(`/api/items/${id}/delete/`, {method:"DELETE"}); load(); }
});

document.getElementById("list").addEventListener("change", async e=>{
  if(e.target.className==="chk" || e.target.className==="ttl"){
    const id=e.target.dataset.id;
    const li=e.target.closest("li");
    const done=li.querySelector(".chk").checked;
    const title=li.querySelector(".ttl").value;
    await fetch(`/api/items/${id}/`, {method:"PUT", headers:{"Content-Type":"application/json"}, body:JSON.stringify({title,done})});
    load();
  }
});
load();
</script>
</body>
</html>
```

---

## 4) Run locally (with Postgres in Docker) 🐳

### a) Start Postgres 🧰

```bash
docker run --name pg \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=djapp \
  -p 5432:5432 -d postgres:16
```

### b) Configure env & migrate 🔧

```bash
# already set in .env: DATABASE_URL=postgres://postgres:postgres@127.0.0.1:5432/djapp
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser  # optional for /admin
```

### c) Run dev server ▶️

```bash
python manage.py runserver 0.0.0.0:8000
# Visit http://127.0.0.1:8000/
```

**Quick API test** 🧪

```bash
# list
curl http://127.0.0.1:8000/api/items/
# create
curl -X POST http://127.0.0.1:8000/api/items/create/ \
  -H 'Content-Type: application/json' -d '{"title":"Buy milk"}'
```

---

## 5) (Optional) Use MySQL instead of Postgres 🐬

**Install driver:**

```bash
pip install mysqlclient
```

**Set `.env`:**

```
DATABASE_URL=mysql://root:root@127.0.0.1:3306/djapp
```

**Start MySQL:**

```bash
docker run --name mysql -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=djapp -p 3306:3306 -d mysql:8
```

**Migrate:**

```bash
python manage.py migrate
```

---

## 6) Deploy to AWS EC2 (Ubuntu) ☁️🐧

### A. Create server 🧾

* **AMI:** Ubuntu 22.04 LTS
* **Type:** t3.micro (demo)
* **Security Group:** allow **22/tcp** (SSH), **80/tcp** (HTTP)

**SSH in:**

```bash
ssh -i /path/key.pem ubuntu@<EC2_PUBLIC_IP>
```

### B. Install system deps 🔩

```bash
sudo apt update -y
sudo apt install -y python3-venv python3-pip nginx postgresql
```

### C. Create DB + user (quick demo; for prod use RDS) 🗄️

```bash
sudo -u postgres psql -c "CREATE USER app WITH PASSWORD 'StrongPass123!';"
sudo -u postgres psql -c "CREATE DATABASE djapp OWNER app;"
```

### D. App directory, venv, install 📦

```bash
sudo mkdir -p /opt/django-3tier
sudo chown ubuntu:ubuntu /opt/django-3tier
cd /opt/django-3tier

python3 -m venv .venv && source .venv/bin/activate

# upload your project files from laptop (use scp/rsync) into /opt/django-3tier
# e.g. scp -i key.pem -r django-3tier/* ubuntu@IP:/opt/django-3tier/

pip install --upgrade pip
pip install -r requirements.txt

# prod .env
cat > .env << 'EOF'
DEBUG=0
SECRET_KEY=please-change
ALLOWED_HOSTS=<EC2_PUBLIC_IP>,<your-domain>
DATABASE_URL=postgres://app:StrongPass123!@127.0.0.1:5432/djapp
EOF

python manage.py collectstatic --noinput
python manage.py migrate
```

### E. Gunicorn (systemd) 🔁

```bash
sudo tee /etc/systemd/system/django.service > /dev/null << 'EOF'
[Unit]
Description=Django 3-Tier (Gunicorn)
After=network.target

[Service]
User=ubuntu
Group=www-data
WorkingDirectory=/opt/django-3tier
Environment="PATH=/opt/django-3tier/.venv/bin"
EnvironmentFile=/opt/django-3tier/.env
ExecStart=/opt/django-3tier/.venv/bin/gunicorn app.wsgi:application --bind 127.0.0.1:8000 --workers 2 --timeout 60
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now django
sudo systemctl status django --no-pager
```

### F. Nginx reverse proxy 🌐

```bash
sudo tee /etc/nginx/sites-available/django > /dev/null << 'EOF'
server {
    listen 80;
    server_name _;
    client_max_body_size 10m;

    location /static/ {
        alias /opt/django-3tier/staticfiles/;
    }

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
EOF

sudo ln -s /etc/nginx/sites-available/django /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

Visit: `http://<EC2_PUBLIC_IP>/` ✅

---

## 7) Common issues & fixes 🧯

* ❌ **403/CSRF in forms** → use `{% csrf_token %}` in templates with POST forms (our demo uses fetch JSON with CSRF exempted for simplicity; in prod, implement CSRF properly).
* ❌ **Bad Gateway (502)** → `systemctl status django` (Gunicorn crashed) or Nginx config typo.
* ❌ **DisallowedHost** → ensure your EC2 IP/domain is in `ALLOWED_HOSTS` (in `.env`).
* ❌ **Static not loading** → run `collectstatic`, ensure Nginx `location /static/` points to `STATIC_ROOT`.
* ❌ **DB auth errors** → check `DATABASE_URL`, DB user/password, and that Postgres is running.

---

## 8) Next steps (prod hardening) 🛡️

* Use **RDS Postgres** (managed DB), security groups, and private subnets.
* Serve **HTTPS** via Let’s Encrypt (`sudo apt install certbot python3-certbot-nginx`).
* Enable **CSRF** and session security; remove `@csrf_exempt` on APIs and use tokens/headers.
* Add **logging** (Gunicorn access/error logs, Django logging config).
* Create a **non-sudo deploy user** and **CI/CD** (GitHub Actions → SSH/rsync or artifacts).

---

**Done!** 🥳 You now have a minimal 3‑tier **Django** app ready for local dev and EC2 deploy.
