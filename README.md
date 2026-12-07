# Permisos de Trabajo · CD Mercado Central

Dashboard para generar e imprimir permisos de trabajo.

## Archivos
- `index.html`: el dashboard.
- `datos.json`: listas (responsables, contratistas, técnicos, sectores, espacios confinados), historial de permisos y próximo número.

## Publicar en GitHub Pages
1. Crear un repositorio nuevo en GitHub (por ejemplo `permisos-de-trabajo`).
2. Subir `index.html`, `datos.json` y este `README.md` con **Add file → Upload files → Commit changes**.
3. Ir a **Settings → Pages**. En *Branch* elegir `main` y la carpeta `/ (root)`, y tocar **Save**.
4. En 1 o 2 minutos el dashboard queda en `https://<usuario>.github.io/permisos-de-trabajo/`.

## Actualizar los datos
GitHub Pages no guarda cambios por sí solo. Cada navegador guarda lo que se hace en él, y `datos.json` es la versión común para todos.

1. Después de emitir permisos o editar listas, tocar **⬇ datos.json** en el dashboard.
2. En el repositorio: **Add file → Upload files**, subir el `datos.json` descargado (reemplaza al anterior) y hacer **Commit**.
3. Al recargar, todos ven las listas, el historial y la numeración actualizados.

Si varias personas emiten permisos desde distintas computadoras, conviene que una sola persona centralice la emisión, o que se actualice `datos.json` después de cada emisión. Así se evita que dos personas usen el mismo número.

> Abrir `index.html` haciendo doble clic en la computadora funciona en *Modo local*, sin leer `datos.json`. Para que lo lea tiene que estar publicado (GitHub Pages).
