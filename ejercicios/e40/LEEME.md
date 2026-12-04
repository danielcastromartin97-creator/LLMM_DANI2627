# E40 · Escucha tu página

Autor: Daniel Castro Martín · Fecha: 04/12/2026

He recorrido el proyecto con el panel **Accessibility** de DevTools (`F12` › Elements ›
Accessibility, activando *Enable full-page accessibility tree*), saltando por regiones y
por títulos como lo haría un lector de pantalla. Estos son los tres problemas que he
encontrado y cómo los he corregido.

## 1. La portada del repositorio no tenía idioma ni título

- **Dónde:** `index.html` (raíz del repositorio).
- **Problema:** no tenía `<!DOCTYPE html>`, ni `lang="es"`, ni `<title>`. El lector de pantalla
  no sabe en qué idioma leer la página y la pestaña no tiene nombre. Además, no tenía regiones.
- **Solución:** esqueleto completo con `lang="es"`, `title`, `header` y `main`.

## 2. El menú de la receta no era una región de navegación

- **Dónde:** `ejercicios/e18/e18-receta.html`.
- **Problema:** el menú de recetas era un `ul` suelto. En el panel no aparecía ninguna región
  *navigation*, así que con un lector de pantalla no se puede saltar directamente al menú.
- **Solución:** el menú va dentro de `<nav aria-label="Menú de recetas">`.

## 3. La biografía no tenía regiones

- **Dónde:** `ejercicios/e06/e06-biografia.html`.
- **Problema:** todo el contenido estaba directamente en el `body`. Al recorrer por regiones
  no aparecía ninguna (ni *banner*, ni *main*, ni *contentinfo*).
- **Solución:** el `h1` va en un `header`, el contenido en `main` y los datos de contacto
  (`address`) en un `footer`.

Las tres páginas se han vuelto a pasar por el validador sin errores.
