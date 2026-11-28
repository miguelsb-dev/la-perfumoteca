# La Perfumoteca

Aplicación web para catalogar, organizar y gestionar colecciones personales de perfumería. Backend en PHP con MySQL, autenticación de usuarios y colecciones privadas.

**Demo:** [biblioteca-perfumes.infinityfreeapp.com](https://biblioteca-perfumes.infinityfreeapp.com/)

## Funcionalidades

- **Catálogo:** exploración de fragancias con fichas (notas olfativas, marcas y familias).
- **Autenticación:** registro e inicio de sesión con sesiones PHP.
- **Listas privadas:** Favoritos, Deseados y Mi Colección por usuario.
- **Interfaz responsiva:** usable en escritorio y móvil.

## Tecnologías

- **Backend:** PHP
- **Base de datos:** MySQL
- **Frontend:** HTML5, CSS3
- **Hosting:** InfinityFree

## Seguridad

Las credenciales de la base de datos viven solo en `db.php`, excluido del repositorio (`.gitignore`). Usa `db.example.php` como plantilla.

## Desarrollo local

1. Clona el repositorio en la raíz de tu servidor local (`htdocs` / `www`).
2. Crea la base de datos en MySQL e importa tu esquema.
3. Copia `db.example.php` a `db.php` y rellena las credenciales locales.
4. Abre la ruta local (ej. `http://localhost/la-perfumoteca`).

---

**Miguel Soto Blanco**
