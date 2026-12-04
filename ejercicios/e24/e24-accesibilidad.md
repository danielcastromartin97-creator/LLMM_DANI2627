# E24 · Revisión de accesibilidad del mini-sitio (E15–E17)

Autor: Daniel Castro Martín · Fecha: 04/12/2026

Lista de comprobación del apartado 6.10 aplicada a las páginas de `e15/`
(`index.html`, `ciclos.html`, `contacto.html`, `galeria.html`, `multimedia.html`).

| # | Comprobación | Antes | Qué he hecho |
|---|---|---|---|
| 1 | `lang` en `<html>` | ✔ Ya estaba (`lang="es"`) | Nada |
| 2 | Imágenes con `alt` adecuado | ⚠ El logo tenía `alt="Inicio"`, poco claro | Cambiado a «Logotipo DAM, ir a la página de inicio». Las fotos de la galería ya tenían `alt` descriptivo |
| 3 | Un único `h1` y títulos sin saltos | ✔ Un `h1` por página, luego `h2` y `h3` | Nada |
| 4 | Enlaces con texto descriptivo | ✔ No hay «pincha aquí»; el menú y los enlaces dicen a dónde van | Nada |
| 5 | Elementos semánticos | ⚠ Había `header` y `nav`, pero faltaban `main` y `footer` | Añadidos `main` y `footer` en las cinco páginas; el `nav` lleva `aria-label="Menú principal"` |
| 6 | Tablas con `th`, `scope` y `caption` | — No hay tablas en el mini-sitio | (Se cumple en E19) |
| 7 | `label` en los formularios | — No hay formularios en el mini-sitio | (Se cumple en E25–E28) |
| 8 | Contraste suficiente | ✔ Texto negro sobre fondo blanco | Nada |
| 9 | Recorrer la página con el teclado (Tab) | ✔ Con Tab se pasa por el logo, el menú, los enlaces, los controles del vídeo y del audio y los iframes, en orden y con el foco visible | Nada |

## Prueba en modo móvil

En DevTools (`F12` › icono de móvil, `Ctrl + Shift + M`), con un iPhone SE (375 px):

- **Antes:** las fotos de la galería (600 px), el vídeo (640 px) y el mapa (600 px) se salían
  por la derecha y aparecía barra de desplazamiento horizontal.
- **Después:** he añadido en cada página
  `img, video { max-width: 100%; height: auto; }` e `iframe { max-width: 100%; }`
  y ya se ajustan al ancho de la pantalla.
