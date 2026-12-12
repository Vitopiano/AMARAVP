# Tema Vito Piano (vitopiano.com): cómo se trabaja

## Fuente única de verdad

- Repositorio: https://github.com/Vitopiano/AMARAVP, rama `main`.
- Está conectado al tema publicado en Shopify **AMARAVP/main** (id `185454887228`).
  - Cada push a `main` se publica solo en la tienda, en uno o dos minutos.
  - Los cambios hechos en el editor de temas de Shopify (personalizar) vuelven a GitHub como commits "Update from Shopify for theme AMARAVP/main".
- Única copia local válida: esta carpeta (`Desktop/_ORGANIZADO/.../casa vito sas/AmaraVP`).
  La de `OneDrive/Documentos/GitHub/AmaraVP` es un clon abandonado de mayo de 2026 y no se usa.

## Reglas

1. **Antes de tocar nada**, ejecuta `git pull`. Así se traen los cambios que Shopify haya escrito desde el editor.
2. Edita los archivos aquí, y luego haz commit y push a `main`. No hay otro camino para publicar.
3. **No edites este tema con las herramientas de tema del conector de Shopify** (`theme_bash`, `theme_commit`, `theme_publish`), ni desde claude.ai ni desde aquí.
   Su espacio de trabajo para este tema tiene copias viejas, de junio y de principios de diciembre de 2026, que no son lo que ven los clientes.
   Un `theme_publish` desde ahí retrocedería la tienda, y Shopify copiaría ese retroceso a GitHub.
   El conector sí sirve para **datos** de la tienda: productos, colecciones, menús y descuentos.
4. Para saber qué está en vivo, no uses `theme_bash`. Mira el sitio público o el historial de `main`.
   Comprobación rápida: el CSS que sirve `https://vitopiano.com` (minificado) debe tener los valores del último commit.

## Cuando Shopify rechaza un archivo

- La sincronización con GitHub rechaza en silencio los archivos inválidos, y con ellos la plantilla JSON que los usa. El push no falla, pero la tienda no cambia.
- Comprobación rápida para una sección: `https://vitopiano.com/?section_id=<nombre-del-archivo>` devuelve 404 si la sección no llegó.
- Para ver el motivo, sube el archivo a un tema **no publicado** con `theme_bash` y luego `theme_commit`: los `pushErrors` dicen qué falla. Ejemplo ya visto: el nombre de una sección (y de sus presets) no puede pasar de 25 caracteres.
- Shopify solo sincroniza los archivos que cambian en cada commit. Si una plantilla fue rechazada, después de arreglar la causa hay que volver a modificarla y subirla.

## Notas

- `core.autocrlf=true` en Windows y `.gitattributes` con `* text=auto`. En la carpeta los archivos tienen CRLF y en GitHub, LF. Es normal.
- Los archivos JSON de `templates/` y `config/` pueden empezar con un comentario `/* ... */`. Hay que quitarlo antes de parsearlos y volver a ponerlo al escribir.
- El umbral de envío gratis por temporada está en `snippets/vp-umbral-envio.liquid`: $500.000 entre el 1 de diciembre de 2026 y el 31 de enero de 2027, y $600.000 el resto del año. El descuento automático en Shopify debe vencer en la misma fecha.
