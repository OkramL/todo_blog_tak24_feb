# Paigaldus
```
git clone https://github.com/OkramL/todo_blog_tak24.git
cd todo_blog_tak24

composer install
cp .env.example .env
```

# Seadista .env fail

APP_URL on selleks et pildid Quillis ka ok oleks kohe.
```
APP_URL=http://127.0.0.1:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=todo_blog_v2
DB_USERNAME=root
DB_PASSWORD=
```

# Rakenduse võti
```
php artisan key:generate
```

# Andmebaas
```
php artisan migrate
# või
php artisan migrate:fresh --seed # ära kasuta fresh, kui andmed on olulised
```

# Frontend
```
npm install
npm run dev
```

# Storage õigused ja Cache puhastus
```
php artisan storage:link
php artisan optimize:clear
```

# Orchid admin kasutaja

```
php artisan orchid:admin
```
