
<div align="center">

<br>

<img src="https://img.shields.io/badge/ENTRE_LÍNEAS-BIBLIOTECA_DIGITAL-542D35?style=flat-square&labelColor=21191B" />

<br><br>

# ENTRE LÍNEAS

### Biblioteca de medianoche

*Hay historias que encuentras. Otras te encuentran a ti.*

Una biblioteca digital donde descubrir libros, explorar nuevos géneros y construir una colección personal.

<br>

[Explorar el proyecto](#la-experiencia) · [Tecnologías](#tecnologías) · [Arquitectura](#arquitectura) · [Instalación](#ejecutar-localmente)

<br>

</div>

---

<div align="center">

<sub>01 / EL PROYECTO</sub>

## La experiencia de leer, a tu manera.

</div>

Entre Líneas es una aplicación web Full Stack desarrollada para explorar el catálogo de Open Library y organizar lecturas desde un espacio personal.

La aplicación combina descubrimiento de libros, recomendaciones por intereses y gestión de favoritos en una interfaz de inspiración gótica y editorial.

<table>
<tr>
<td width="50%" valign="top">

**01 — PARA TI**

Una selección de libros basada en los intereses guardados en cada cuenta.

</td>
<td width="50%" valign="top">

**02 — DESCUBRIR**

Búsqueda de libros mediante la combinación de hasta tres géneros literarios.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**03 — MI ESTANTE**

Una colección personal para guardar y consultar libros favoritos.

</td>
<td width="50%" valign="top">

**04 — MIS GUSTOS**

Gestión de preferencias para personalizar las recomendaciones.

</td>
</tr>
</table>

<div align="center">
<sub>CUENTAS PERSONALES · CATÁLOGO EXTERNO · RECOMENDACIONES · FAVORITOS</sub>
</div>

---

<div align="center">

<sub>02 / STACK</sub>

## Tecnologías

Las herramientas utilizadas en el desarrollo.

</div>

<table>
<tr>
<td width="50%" valign="top">

**FRONTEND**

<img src="https://skillicons.dev/icons?i=react,js,vite" />

React · JavaScript · JSX · Vite

</td>
<td width="50%" valign="top">

**BACKEND**

<img src="https://skillicons.dev/icons?i=nodejs,express" />

Node.js · Express

</td>
</tr>
<tr>
<td width="50%" valign="top">

**DATABASE**

<img src="https://skillicons.dev/icons?i=sqlite" />

SQLite

</td>
<td width="50%" valign="top">

**DEVELOPMENT TOOLS**

<img src="https://skillicons.dev/icons?i=git,npm" />

Git · npm

</td>
</tr>
</table>

**External service:** [Open Library API](https://openlibrary.org/)

---

<div align="center">

<sub>03 / ESTRUCTURA</sub>

## Arquitectura del proyecto

</div>

El proyecto separa la interfaz de usuario de la lógica del servidor, manteniendo responsabilidades diferenciadas entre frontend y backend.

```text
entre-lineas-biblioteca/
│
├── client/
│   └── React + JSX + Vite
│
├── server/
│   ├── API REST
│   ├── autenticación
│   └── data/
│       └── users.sqlite
│
├── package.json
└── README.md
```

| Capa | Responsabilidad |
|:--|:--|
| Client | Interfaz, componentes y navegación. |
| Server | Rutas, autenticación y lógica de aplicación. |
| SQLite | Persistencia de usuarios, preferencias y favoritos. |
| Open Library | Consulta de libros y portadas. |

En desarrollo, Vite ejecuta el frontend en el puerto `5173`, mientras Express gestiona el backend en el puerto `3001`. Las solicitudes a `/api` se redirigen mediante el proxy de Vite.

Para producción, Express sirve la API y los archivos compilados del frontend desde un mismo servidor.

---

<div align="center">

<sub>04 / IMPLEMENTACIÓN</sub>

## Decisiones técnicas

</div>

<details>
<summary><strong>Autenticación y gestión de sesiones</strong></summary>

- Registro e inicio de sesión de usuarios.
- Contraseñas almacenadas mediante hashes `scrypt`.
- Sesiones mediante cookies firmadas con opciones `HttpOnly` y `SameSite=Lax`.
- Clave de sesión configurable mediante `SESSION_SECRET`.

</details>

<details>
<summary><strong>Persistencia con SQLite</strong></summary>

- Almacenamiento de cuentas, preferencias y libros favoritos.
- Creación automática de la base de datos y sus tablas.
- Persistencia de información entre reinicios del servidor.
- Importación única de datos desde el antiguo archivo `users.json`, cuando está presente, conservando el archivo original como respaldo.

</details>

<details>
<summary><strong>Integración con Open Library</strong></summary>

La aplicación utiliza la Open Library Search API para consultar títulos según los géneros seleccionados por el usuario.

- Consultas mediante el parámetro `subject`.
- Combinación de uno a tres intereses.
- Obtención de portadas mediante Open Library Covers.

Recursos utilizados:

- [Search API](https://openlibrary.org/search.json)
- [Covers API](https://covers.openlibrary.org/)

</details>

<details>
<summary><strong>API REST</strong></summary>

| Método | Endpoint | Función |
|:--|:--|:--|
| GET | `/api/health` | Comprobar estado del servidor |
| POST | `/api/auth/register` | Registrar usuario |
| POST | `/api/auth/login` | Iniciar sesión |
| POST | `/api/auth/logout` | Cerrar sesión |
| GET | `/api/auth/me` | Consultar sesión |
| PUT | `/api/auth/preferences` | Actualizar preferencias |
| POST | `/api/auth/favorites` | Gestionar favoritos |
| POST | `/api/recommendations` | Consultar recomendaciones |

Ejemplo de datos enviados al endpoint de recomendaciones:

```json
{
  "interests": ["fantasy", "mystery"]
}
```

Géneros disponibles: `fantasy`, `science-fiction`, `romance`, `mystery`, `history` y `adventure`.

</details>

---

<div align="center">

<sub>05 / CONFIGURACIÓN</sub>

## Ejecutar localmente

</div>

**Requisitos**

- Node.js 22.12 o posterior.
- npm.
- Conexión a internet para consultar Open Library y cargar recursos externos.

**1. Clonar el repositorio**

```bash
git clone https://github.com/Valerie-709/entre-lineas-biblioteca.git
cd entre-lineas-biblioteca
```

**2. Instalar dependencias**

```bash
npm install
```

**3. Iniciar el entorno de desarrollo**

```bash
npm run dev
```

**4. Abrir en el navegador**

```text
http://localhost:5173/
```

La base de datos SQLite se crea automáticamente al iniciar el servidor. Desde la aplicación puedes registrar una cuenta y comenzar a guardar tus preferencias y favoritos.

**Compilar y ejecutar**

```bash
npm run lint
npm run build
npm start
```

La versión integrada estará disponible en:

```text
http://localhost:3001/
```

---

<div align="center">

<sub>06 / DESARROLLO</sub>

## Del frontend al backend

</div>

El desarrollo de Entre Líneas implicó trabajar en diferentes capas de una aplicación web:

<table>
<tr>
<td width="50%" valign="top">

**Desarrollo de interfaces**

Construcción de componentes y organización de la experiencia de usuario con React.

</td>
<td width="50%" valign="top">

**Lógica del servidor**

Creación de rutas, manejo de solicitudes HTTP y autenticación con Express.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Bases de datos**

Integración de SQLite para gestionar usuarios, preferencias y colecciones personales.

</td>
<td width="50%" valign="top">

**Consumo de APIs**

Integración de Open Library para consultar información de libros y generar recomendaciones.

</td>
</tr>
</table>

---

<div align="center">

<br>

<img src="https://img.shields.io/badge/ENTRE_LÍNEAS-542D35?style=for-the-badge&labelColor=21191B" />

<br><br>

*Cada libro abre una puerta. Cada lector elige dónde entrar.*

<sub>FULL STACK WEB DEVELOPMENT PROJECT</sub>

<br><br>

</div>
