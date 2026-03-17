# Pokedex Backend API

Este es el backend oficial del proyecto **Pokedex**, construido utilizando el framework [NestJS](https://nestjs.com/) y base de datos **MongoDB**.

## 📋 Prerrequisitos

Asegúrate de tener instalado en tu entorno local:

- [Git](https://git-scm.com/)
- [Node.js](https://nodejs.org/es/) (Se recomienda la versión 18 o superior)
- [Docker](https://www.docker.com/) (Recomendado para levantar la base de datos rápidamente sin configuraciones manuales)

## 🚀 Instalación y Ejecución Local

Sigue estos pasos para arrancar el servidor backend.

### 1. Clonar el repositorio

Abre una terminal y clona este repositorio en tu equipo:

```bash
git clone https://github.com/jehison-Gomez/Backend-Pokedex
cd Backend-Pokedex
```

### 2. Levantar la Base de Datos (MongoDB)

El proyecto incluye un script de `docker-compose.yml` que facilita el despliegue de la imagen oficial de base de datos de MongoDB.

Asegúrate de tener la aplicación de Docker andando y ejecuta:

```bash
docker-compose up -d
```
> Esto iniciará un contenedor en tu sistema exponiendo el puerto `27017` y creando una base de datos lista llamada `pokedex`.

### 3. Instalar Dependencias

A continuación, instala todos los módulos y dependencias de la aplicación mediante NPM:

```bash
npm install
```

### 4. Iniciar el Servidor

Levanta el servidor en modo desarrollo:

```bash
npm run start:dev
```
> El servidor NestJS quedará escuchando por defecto en el puerto correspondiente (ejemplo: `http://localhost:3000/`). ¡No cierres esta terminal!

---

## 🛠️ Tecnologías Principales

- **[NestJS](https://nestjs.com/)** (Node.js framework backend)
- **[MongoDB](https://www.mongodb.com/)** via Docker
- **Mongoose** (ORM)
- **TypeScript**

¡Listo! El backend ya está funcionando, conectado a MongoDB y listo para recibir peticiones del frontend.
