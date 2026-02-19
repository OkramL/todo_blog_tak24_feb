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

# Tegevused

Tegevused mida tehti, selle projekti raames on leitavad
[siit](COMMANDS.md). See eeldab, et on eelmise tunni toimiv lahendus. [Õpetaja versioon eelmise tunni lõpust](https://github.com/OkramL/todo_blog_tak24).

# Ülesanne

1. Kommentaaride logisse parandada actor_id kas user_id (kommenteerija) või admin_id (administraator). Kui võimalus, siis mõlemad! (Loogika)
2. Kui kommentaar on > 120 märki, siis nupp reale mis avab Modal täispika kommentaariga.
3. Lisa admin "ava vaatele" vähemalt 5 statistilist infot ToDo kohta

# Ekstra täiendus
Luua juhuslikud andmed viiele tabelile. Andmed võivad olla staatilised, kuid peavad olema mõistlikud ja võimalusel vigade vabad. Neid peab saama lisada peale projekti kloonimist või andmete uuendamiseks käsklusega
```
php artisan migrate:fresh --seed
```
Tabelid on järgnevad (järjekord juhuslik):
1. todos
2. posts
3. reactions
4. comments
5. users

# Tingimused tabeli kirjetele
Selleks, et oleks mõistlikud andmed peavad olema sellised tabeli kirjed (tabelite kaupa). Mõistlik tähendab et see pole "alskjdf laks jdf" vaid "Osta piima", "Homme on ilus ilm kui vihma ei saja". 

## Tabel todos

1. Vähemalt neli todo ülesannet
   - Tehtud ilma tähtajata
   - Tehtud tähtajaga õigeaegselt
   - Tegemata ilma tähtajata
   - Tegemata tähtaeg ületatud
2. Vähemalt ühel ülesandel on ka kirjeldus

## Tabel posts

1. Vähemalt kolm postitust
   - Üks avaldatud
   - Üks mustand
   - üks avaldatakse tulevikus
2. Vähemalt üks päise pildiga postitus (nähtav)
3. Vähemalt üks sisu pildiga postitus (nähtav)
4. Postitused ja sissejuhatava tekst (kui on), peavad olema pikemad kui üks sõna või kolme sõnaline lause.

## Tabel users
1. admin kasutaja on id=1
2. vähemalt kolm muud kasutajat (mitte admin)
   - sisselogimise andmeid peab teadma

## Tabel comments
1. Igal postitusel peab olema 1..10 kommentaari olemasolevate kasutajatega
2. 1..3 kommentaari on peidetud

## Tabel reaction
1. Postituse avalehel peab olema kolm postitust, kus iga postituse meeldimine on erinev.
