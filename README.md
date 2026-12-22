> **Esta web ya no se mantiene aquí.** Desde el 22-12-2026 su contenido vive en [str3dlok.github.io](https://github.com/Str3Dlok/str3dlok.github.io), carpeta `Tesis-Web`. Este repositorio queda como copia del historial.

> La aplicación CHOPT está en la carpeta `CHOPT-Web` de ese mismo repositorio.

# CHOPT-Web

Web y bitácora de la tesis doctoral de Alejandro Baeza (Str3Dlok), hecha con Jekyll y publicada con GitHub Pages en https://str3dlok.github.io/CHOPT-Web/

**CHOPT** viene de *Cultural Heritage Optimization* (**C** + **H** + **OPT**). Es la aplicación en desarrollo que reúne el conocimiento de la tesis y que se ofrecerá al público al terminarla.

## Partes del proyecto
Cada parte tiene su propio repositorio, para no mezclar código ni credenciales:
- **CHOPT-Web** (este): página principal, bitácora y contacto. Solo contenido público.
- **CHOPT-Blender**: add-on de Blender para el flujo de trabajo completo (en desarrollo).
- **Visor web**: visualizador de modelos 3D (en repositorio aparte). Desde aquí solo se enlaza.

## Enlazar el visor
Poner su dirección en `visor_url`, dentro de `_config.yml`. Mientras esté vacío, el menú lleva a `visor.html`, que avisa de que está en desarrollo. No guardar aquí código, claves ni credenciales del visor.

## Enlaces internos
La web cuelga de `/CHOPT-Web/`, así que en las entradas no valen las rutas que empiezan por `/`. Para enlazar otra entrada: `[texto]({{ site.baseurl }}{% post_url AAAA-MM-DD-titulo %})`; para otra página: `[texto]({{ '/bitacora/' | relative_url }})`.

## Si se renombra el repositorio
La dirección de la web incluye el nombre del repositorio. Hay que actualizar `baseurl` y `author.url` en `_config.yml`, `url` en `_data/authors.yml` y la dirección en `README.md`, `SECURITY.md` y `assets/img/og-image.png`.

## Estructura
- `index.html`: página de inicio.
- `bitacora.html`: archivo de entradas con filtro por hashtag (se generan solos a partir de las entradas). Admite `?tag=nombre`.
- `visor.html`: acceso al visor web mientras está en desarrollo.
- `contacto.html`: perfil y redes.
- `_posts/`: una entrada por archivo, con el nombre `AAAA-MM-DD-titulo.md`.
- `_plantillas/entrada.md`: plantilla con todos los campos de una entrada (no se publica).
- `assets/`: estilos, scripts (`site.js` común, `bitacora.js` filtro) e imágenes. Las imágenes de las entradas van en `assets/img/posts/`.

## Campos de cada entrada
`title`, `date`, `author`, `image`, `description` (corta, se ve en la bitácora), `resumen` (amplia, dentro de la entrada) y `tags` (hashtags). Opcionales: `youtube` y `sketchfab`. La declaración de uso de IA va en el pie de todas las páginas.

## Interfaz
Tres temas (Oscuro, Claro y Neón) que se guardan en el navegador. Incluye una rejilla que se ilumina bajo el cursor, un botón flotante para ir arriba o abajo, desplazamiento suave en los enlaces internos, migas de pan y navegación anterior/siguiente (también con las flechas del teclado).

## Normas de contenido
La bitácora es pública. No incluye resultados concretos, tablas, parámetros, herramientas propias ni nombres de personas, entidades, obras o colaboradores.
