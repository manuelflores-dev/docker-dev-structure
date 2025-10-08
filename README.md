# Docker-Dev Stack

Este repositorio contiene un entorno de desarrollo Docker para múltiples proyectos PHP con Nginx, MariaDB, MySQL y soporte para PHP-FPM, Composer y Node.js.  

Permite tener:

- Múltiples proyectos en la carpeta `projects/`
- Logs accesibles en `logs/`
- Bases de datos persistentes mediante volúmenes Docker
- Configuración parametrizable vía `.env`

---

## 🔹 Requisitos Previos

- **Windows 10/11 (Pro o Enterprise recomendado)**
- **WSL2** (Windows Subsystem for Linux)
- **Ubuntu 24.04** (u otra versión compatible)
- **Docker Desktop** con soporte WSL2

---

## 1️⃣ Instalación de WSL2 en Windows

1. Abre PowerShell como Administrador y ejecuta:

```powershell
wsl --install
Para verificar la versión de WSL:

wsl --list --verbose


Debería mostrar Ubuntu con versión 2.

Reinicia tu PC si es necesario.

2️⃣ Instalación de Ubuntu 24 en WSL

Abre Microsoft Store y busca Ubuntu 24.04 LTS

Instálalo y ejecútalo

Configura usuario y contraseña de Linux

Verifica la instalación:

lsb_release -a

3️⃣ Configuración inicial en Ubuntu

Actualiza paquetes:

sudo apt update && sudo apt upgrade -y


Instala dependencias básicas:

sudo apt install -y curl git unzip vim build-essential

4️⃣ Instalación de Docker en Ubuntu (WSL2)

Instala Docker siguiendo la guía oficial:

sudo apt install -y docker.io
sudo systemctl enable docker
sudo systemctl start docker


Agrega tu usuario al grupo docker para no usar sudo:

sudo usermod -aG docker $USER


Cierra sesión y vuelve a entrar para aplicar cambios.

Verifica la instalación:

docker --version
docker-compose --version

5️⃣ Preparación del proyecto

Clona este repositorio:

git clone https://github.com/tu-usuario/docker-dev.git
cd docker-dev


Crea y ajusta tu archivo .env según tus necesidades:

cp .env.example .env


Estructura de carpetas:

docker-dev/
├─ docker/          # Configs de Docker: php, nginx, mariadb, mysql
├─ logs/            # Logs de contenedores
├─ projects/        # Tus proyectos PHP
├─ docker-compose.yml
├─ .env
└─ README.md

6️⃣ Levantar el entorno Docker
docker-compose up -d


-d → ejecuta los contenedores en segundo plano

Comprueba que los contenedores estén corriendo:

docker ps

7️⃣ Acceder a los servicios

PHP-FPM → vía Nginx (http://localhost:8080 o el puerto definido en .env)

Bases de datos:

MariaDB: puerto definido en .env

MySQL: puerto definido en .env

Ejemplo para conectarte desde PHPMyAdmin o terminal:

mysql -h 127.0.0.1 -P 3308 -u my_user -p

8️⃣ Logs

PHP → ./logs/php

Nginx → ./logs/nginx

MariaDB → ./logs/mariadb

MySQL → ./logs/mysql

9️⃣ Notas adicionales

Composer está instalado y listo. Puedes usarlo dentro del contenedor PHP:

docker exec -it ${PHP_CONTAINER} composer install


Node.js, Sass y Terser ya están disponibles en el contenedor PHP.

Los datos de las bases de datos se mantienen persistentes en volúmenes Docker (mariadb_data y mysql_data).