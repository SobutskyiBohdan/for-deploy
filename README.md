# Керівництво з деплою проектів

Це керівництво описує процес налаштування SSH-доступу до GitHub, встановлення Docker і залежностей, налаштування оточення, отримання SSL-сертифікатів та деплою проекту з використанням Docker Compose і Nginx.

Відеоінструкція: https://youtu.be/MORz2S5Bm0A?si=OkiFpouUtF8W09Hl

---

## 1. Налаштування SSH-доступу до GitHub

Для безпечної роботи з репозиторіями на GitHub налаштуйте SSH-ключі.

### Кроки:
1. **Генерація SSH-ключа**  
   Виконайте команду для створення нового ключа. Замініть `your_email@example.com` на вашу електронну пошту.
   ```
   ssh-keygen -t ed25519 -C "your_email@example.com"
   ```

2. **Запуск SSH-агента та додавання ключа**  
   Запустіть SSH-агент і додайте ваш приватний ключ.
   ```
   eval "$(ssh-agent -s)"
   ssh-add ~/.ssh/id_ed25519
   ```

3. **Копіювання публічного ключа**  
   Виведіть публічний ключ і скопіюйте його в налаштування GitHub (розділ SSH and GPG keys).
   ```
   cat ~/.ssh/id_ed25519.pub
   ```

---

## 2. Встановлення Docker і залежностей

Для роботи проекту на сервері встановіть Docker, Docker Compose і Nginx.

### Встановлення Docker
1. **Оновлення системи та встановлення залежностей**  
   ```
   sudo apt-get update
   sudo apt-get install ca-certificates curl
   ```

2. **Додавання ключів та репозиторію Docker**  
   ```
   sudo install -m 0755 -d /etc/apt/keyrings
   
   sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
   
   sudo chmod a+r /etc/apt/keyrings/docker.asc
   
   echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && 
   
   echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
   
   sudo apt-get update
   ```

3. **Встановлення Docker та його компонентів**  
   ```
   sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
   ```

4. **Додавання поточного користувача до групи Docker**  
   Це дозволить запускати Docker-команди без `sudo`.
   ```
   sudo usermod -aG docker $USER
   newgrp docker
   ```

### Встановлення Docker Compose
1. **Завантаження та встановлення Docker Compose**  
   ```
   sudo curl -L "https://github.com/docker/compose/releases/download/v2.24.5/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
   sudo chmod +x /usr/local/bin/docker-compose
   ```

### Встановлення Nginx та Certbot
1. **Встановлення Nginx та інструментів для отримання SSL-сертифікатів**  
   ```
   sudo apt update
   sudo apt install nginx certbot python3-certbot-nginx
   ```

---

## 3. Налаштування змінних оточення

Створіть файл `.env` на сервері зі змінними оточення для вашого проекту. Приклад:

```
SECRET_KEY='django-insecure-j-1yji9f8sncumd=+px(c=i+&)9ww3un+vx=6tyn11_ge%^xb!'
POSTGRES_DB=name
POSTGRES_USER=name
POSTGRES_PASSWORD=name
POSTGRES_HOST=db
POSTGRES_PORT=5432
```

> **Примітка**: Замініть значення на ваші власні. Зберігайте файл `.env` у безпечному місці і не додавайте його до репозиторію.

---

## 4. Налаштування Nginx та отримання SSL-сертифікатів

Для роботи сайту налаштуйте Nginx і отримайте SSL-сертифікати через Certbot.

### Налаштування Nginx до отримання сертифікатів
Створіть конфігураційний файл Nginx з наступним вмістом:

```
events {}

http {
    server {
        listen 80;
        server_name domen.com www.domen.com;

        location / {
            proxy_pass http://web:8000;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }

        location /static/ {
            alias /app/static/;
        }

        location /media/ {
            alias /app/media/;
        }
    }
}
```

> **Замініть** `domen.com` на ваш домен.

### Отримання SSL-сертифікатів
1. **Запуск Certbot для автоматичного налаштування HTTPS**  
   ```
   sudo certbot --nginx -d domen.com -d www.domen.com
   ```

2. **Зупинка сервісів Nginx**  
   Після отримання сертифікатів зупиніть Nginx-контейнер і системний Nginx:
   ```
   docker-compose stop nginx
   sudo systemctl stop nginx
   ```

### Оновлення конфігурації Nginx після отримання сертифікатів
Після отримання сертифікатів оновіть файл `nginx.conf`:

```
events {}

http {
    include /etc/nginx/mime.types;
    server_tokens off;
    client_max_body_size 10M;

    upstream django {
        server web:8000;
    }

    server {
        listen 80;
        server_name domen.com www.domen.com;
        return 301 https://$host$request_uri;
    }

    server {
        listen 443 ssl;
        server_name domen.com www.domen.com;

        ssl_certificate /etc/letsencrypt/live/domen.com/fullchain.pem;
        ssl_certificate_key /etc/letsencrypt/live/domen.com/privkey.pem;

        location / {
            proxy_pass http://django;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }

        location /static/ {
            alias /app/static/;
        }

        location /media/ {
            alias /app/media/;
        }
    }
}
```

> **Замініть** `domen.com` на ваш домен.

---

## 5. Налаштування Django

### Обмеження розміру файлів, що завантажуються
У файлі `settings.py` вашого Django-проекту додайте наступні рядки для обмеження розміру файлів, що завантажуються, до 10 МБ:

```
FILE_UPLOAD_MAX_MEMORY_SIZE = 10485760  # 10 МБ (у байтах)
DATA_UPLOAD_MAX_MEMORY_SIZE = 10485760  # 10 МБ (у байтах)
```

---

## 6. Деплой проекту

### Збірка та запуск контейнерів
1. **Запуск проекту за допомогою Docker Compose**  
   ```
   docker-compose up --build -d
   ```

2. **Збір статичних файлів**  
   Виконайте команду для збору статичних файлів Django:
   ```
   docker-compose exec web python manage.py collectstatic --noinput
   ```

3. **Створення суперкористувача**  
   Створіть адміністратора для доступу до адмін-панелі Django:
   ```
   docker-compose exec web python manage.py createsuperuser
   ```

---

## 7. Корисні команди

- **Перезапуск контейнерів**:
  ```
  docker-compose down && docker-compose up --build -d
  ```

- **Перевірка логів**:
  ```
  docker-compose logs
  ```

- **Зупинка всіх контейнерів**:
  ```
  docker-compose down
  ```

---

## 8. Примітки

- Переконайтеся, що ваш домен (`domen.com`) вказано правильно у всіх конфігураціях.
- Регулярно оновлюйте SSL-сертифікати за допомогою `certbot renew`.
- Зберігайте файл `.env` у безпечному місці і не комітьте його до репозиторію.
- Якщо виникають помилки, перевірте логи Docker (`docker-compose logs`) або Nginx (`/var/log/nginx/error.log`).
- Не забудьте прив'язати DNS-адреси домену до сервера.

---

*Створено для спрощення деплою ваших проектів!*