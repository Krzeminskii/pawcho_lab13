# PAwChO - Laboratorium 13 i 13D: LEMP Stack + Docker Secrets

**Autor:** Jan Krzemiński  101605

---
## CZĘŚĆ OBOWIĄZKOWA

### 1. Odpowiedź na pytanie z instrukcji
**Do której sieci powinien być podłączony serwer phpMyAdmin i dlaczego?**
Serwer phpMyAdmin został podłączony wyłącznie do sieci `backend`. Wynika to z faktu, że jego głównym zadaniem jest bezpośrednia komunikacja z bazą danych, która zgodnie z wytycznymi znajduje się w tej samej sieci wewnętrznej. Aby oba kontenery mogły wymieniać dane, muszą współdzielić sieć izolowaną. Dostęp do interfejsu phpMyAdmin dla użytkownika z zewnątrz jest zrealizowany poprzez mapowanie portu na hosta (w tym przypadku `6001:80`), dlatego podłączanie tego kontenera dodatkowo do sieci `frontend` jest całkowicie zbędne z punktu widzenia architektury i bezpieczeństwa.

### 2. Utworzenie struktury katalogów i plików konfiguracyjnych
W pierwszej kolejności przygotowano strukturę projektu oraz niezbędne pliki źródłowe i konfiguracyjne.

**Struktura katalogów:**
* `html/` – katalog zawierający pliki źródłowe serwowane przez serwer WWW.
* `nginx/` – katalog zawierający pliki konfiguracyjne dla serwera Nginx.

**Plik `html/index.php`:**
Utworzono plik testowy, który wywołuje stronę startową oraz funkcję `phpinfo()`, udowadniając poprawne parsowanie skryptów przez PHP-FPM:

```php
<?php
echo "<h1>Laboratorium 13</h1>";
echo "<p>Serwer Nginx połączył się z kontenerem PHP i poprawnie przetworzył ten plik.</p>";
phpinfo();
?>
```

**Plik `nginx/default.conf`:**
Skonfigurowano serwer Nginx tak, aby przekazywał żądania plików `.php` za pomocą protokołu FastCGI do kontenera z usługą PHP na port `9000`:

```nginx
server {
    listen 80;
    server_name localhost;
    
    root /var/www/html;
    index index.php index.html index.htm;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ \.php$ {
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        fastcgi_pass php:9000; 
        fastcgi_index index.php;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param PATH_INFO $fastcgi_path_info;
    }
}
```

### 3. Utworzenie pliku docker-compose i uruchomienie środowiska
Utworzono bazowy plik `docker-compose.yaml` wykorzystujący oficjalne obrazy z precyzyjnie określonymi tagami (`nginx:1.25-alpine`, `php:8.2-fpm-alpine`, `mysql:8.0`, `phpmyadmin:5.2-apache`). Skonfigurowano odpowiednie sieci (`frontend`, `backend`) oraz porty (4001 dla Nginx, 6001 dla phpMyAdmin). Finalna, kompletna wersja tego pliku, rozbudowana o obsługę sekretów, znajduje się w sekcji opisującej część nieobowiązkową.

```yaml
services:
  # 1. Serwer WWW Nginx
  nginx:
    image: nginx:1.25-alpine
    container_name: lemp_nginx
    ports:
      - "4001:80"
    volumes:
      - ./html:/var/www/html
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf
    networks:
      - frontend
      - backend
    depends_on:
      - php

  # 2. Interpreter PHP (PHP-FPM)
  php:
    image: php:8.2-fpm-alpine
    container_name: lemp_php
    volumes:
      - ./html:/var/www/html
    networks:
      - backend

  # 3. Baza danych MySQL
  mysql:
    image: mysql:8.0
    container_name: lemp_mysql
    environment:
      MYSQL_ROOT_PASSWORD: root_password_123
      MYSQL_DATABASE: testowa_baza
      MYSQL_USER: test_user
      MYSQL_PASSWORD: test_password_123
    networks:
      - backend

  # 4. Narzędzie phpMyAdmin
  phpmyadmin:
    image: phpmyadmin:5.2-apache
    container_name: lemp_pma
    ports:
      - "6001:80"
    environment:
      PMA_HOST: mysql
      PMA_PORT: 3306
    networks:
      - backend
    depends_on:
      - mysql

# Deklaracja sieci używanych w projekcie
networks:
  frontend:
  backend:
```
Uruchomienie środowiska wykonano za pomocą polecenia:

```bash
docker compose up -d
```
**Wynik z terminala:**
```text
PS C:\chmury\lab13_lemp> docker compose up -d
[+] up 66/66
 ✔ Image php:8.2-fpm-alpine    Pulled                                                            22.5s
 ✔ Image phpmyadmin:5.2-apache Pulled                                                            48.3s
 ✔ Image nginx:1.25-alpine     Pulled                                                             9.8s
 ✔ Image mysql:8.0             Pulled                                                            48.0s
 ✔ Network lab13_lemp_backend  Created                                                            0.1s
 ✔ Network lab13_lemp_frontend Created                                                            0.1s
 ✔ Container lemp_php          Started                                                            1.4s
 ✔ Container lemp_mysql        Started                                                            1.4s
 ✔ Container lemp_pma          Started                                                            1.2s
 ✔ Container lemp_nginx        Started                                                            1.3s

What's next:
    Filter, search, and stream logs from all your Compose services
    in one place with Docker Desktop's Logs view. docker-desktop://dashboard/logs?appId=lab13_lemp
```

Weryfikację statusu uruchomionych kontenerów oraz przypisanych im portów przeprowadzono poleceniem:

```bash
docker compose ps
```
**Wynik z terminala:**
```text
PS C:\chmury\lab13_lemp> docker compose ps
NAME         IMAGE                   COMMAND                  SERVICE      CREATED          STATUS          PORTS
lemp_mysql   mysql:8.0               "docker-entrypoint.s…"   mysql        14 seconds ago   Up 12 seconds   3306/tcp, 33060/tcp
lemp_nginx   nginx:1.25-alpine       "/docker-entrypoint.…"   nginx        13 seconds ago   Up 12 seconds   0.0.0.0:4001->80/tcp, [::]:4001->80/tcp
lemp_php     php:8.2-fpm-alpine      "docker-php-entrypoi…"   php          14 seconds ago   Up 12 seconds   9000/tcp
lemp_pma     phpmyadmin:5.2-apache   "/docker-entrypoint.…"   phpmyadmin   13 seconds ago   Up 12 seconds   0.0.0.0:6001->80/tcp, [::]:6001->80/tcp
```

### 4. Dowody poprawnego działania
Poniższe zrzuty ekranu dokumentują poprawne działanie środowiska.
* **Nginx + PHP-FPM:** Aplikacja odpowiada pod adresem `localhost:4001` i poprawnie przetwarza skrypt `index.php`.
<img width="940" height="256" alt="Zrzut ekranu 2026-06-05 205716" src="https://github.com/user-attachments/assets/fb32ef56-81fd-4a0e-9db1-5ac0b5fc0504" />

* **phpMyAdmin + MySQL:** Poprawne zalogowanie pod adresem `localhost:6001` oraz pomyślna inicjalizacja testowej bazy danych.
<img width="953" height="608" alt="obraz" src="https://github.com/user-attachments/assets/fce9a42b-f273-4a1d-8007-4b2a9cccde30" />



---

## CZĘŚĆ NIEOBOWIĄZKOWA (13D)

**Wykonane czynności:**
1. Utworzono lokalne pliki tekstowe `db_root_password.txt` oraz `db_password.txt` zawierające docelowe hasła.
2. Dodano sekcję `secrets` (top-level element) do konfiguracji w pliku `docker-compose.yaml`, wiążąc sekrety z fizycznymi plikami.
3. Zmodyfikowano usługi `mysql` i `phpmyadmin`, montując w nich zdefiniowane sekrety (w ścieżce `/run/secrets/`) i zamieniając standardowe zmienne na te obsługujące odczyt z plików (z przyrostkiem `_FILE`).

### 1. Zmodyfikowany plik konfiguracyjny

```yaml
services:
  nginx:
    image: nginx:1.25-alpine
    container_name: lemp_nginx
    ports:
      - "4001:80"
    volumes:
      - ./html:/var/www/html
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf
    networks:
      - frontend
      - backend
    depends_on:
      - php

  php:
    image: php:8.2-fpm-alpine
    container_name: lemp_php
    volumes:
      - ./html:/var/www/html
    networks:
      - backend

  mysql:
    image: mysql:8.0
    container_name: lemp_mysql
    environment:
      MYSQL_ROOT_PASSWORD_FILE: /run/secrets/db_root_password
      MYSQL_DATABASE: testowa_baza
      MYSQL_USER: test_user
      MYSQL_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_root_password
      - db_password
    networks:
      - backend

  phpmyadmin:
    image: phpmyadmin:5.2-apache
    container_name: lemp_pma
    ports:
      - "6001:80"
    environment:
      PMA_HOST: mysql
      PMA_PORT: 3306
    networks:
      - backend
    depends_on:
      - mysql

networks:
  frontend:
  backend:

secrets:
  db_root_password:
    file: ./db_root_password.txt
  db_password:
    file: ./db_password.txt
```

### 2. Weryfikacja działania po modyfikacji
Aby mechanizm Secrets oraz zmienne `_FILE` zadziałały poprawnie podczas inicjalizacji bazy danych MySQL, konieczne było całkowite usunięcie starych kontenerów oraz podpiętych do nich wolumenów (aby zresetować stan bazy), a następnie ponowne podniesienie infrastruktury.

Użyte polecenia:

```bash
docker compose down -v
docker compose up -d
```
**Wynik z terminala:**
```text
PS C:\chmury\lab13_lemp> docker compose down -v
[+] down 6/6
 ✔ Container lemp_pma          Removed                                                            1.4s
 ✔ Container lemp_nginx        Removed                                                            0.6s
 ✔ Container lemp_php          Removed                                                            0.3s
 ✔ Container lemp_mysql        Removed                                                            1.4s
 ✔ Network lab13_lemp_backend  Removed                                                            0.3s
 ✔ Network lab13_lemp_frontend Removed                                                            0.6s
PS C:\chmury\lab13_lemp> docker compose up -d
[+] up 6/6
 ✔ Network lab13_lemp_backend  Created                                                            0.0s
 ✔ Network lab13_lemp_frontend Created                                                            0.1s
 ✔ Container lemp_mysql        Started                                                            0.9s
 ✔ Container lemp_php          Started                                                            0.8s
 ✔ Container lemp_nginx        Started                                                            1.3s
 ✔ Container lemp_pma          Started                                                            1.3s

```

### 3. Dowody poprawnego działania
Po wdrożeniu modyfikacji i mechanizmu Secrets, cały stack LEMP działa bez zakłóceń, a serwer Nginx prawidłowo wyświetla wymaganą stronę startową. Poniższy zrzut ekranu udowadnia, że logowanie do usługi phpMyAdmin z wykorzystaniem bezpiecznego hasła (zamontowanego w kontenerze z pliku `.txt`) przebiegło pomyślnie, a baza danych została zainicjowana.

<img width="941" height="329" alt="obraz" src="https://github.com/user-attachments/assets/e6f74174-7ff1-427b-8a8b-6c46666f3127" />

<img width="955" height="639" alt="obraz" src="https://github.com/user-attachments/assets/4eeacf8b-a10c-429f-9005-ae88c0d5b1dc" />
