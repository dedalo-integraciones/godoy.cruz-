# Dédalo Integraciones - Gestión de Prospectos

Sitio estático de gestión de prospectos para **Godoy Cruz, Mendoza**: directorio de 517 comercios, ruta de visitas en 25 jornadas y el Panel de Administración de solo lectura.

## Direcciones

- Sitio: https://dedalo-integraciones.github.io/godoy.cruz-/
- Panel de Administración: https://dedalo-integraciones.github.io/godoy.cruz-/panel.html
- API (Cloudflare Worker): https://godoy-cruz-api.dedalointegraciones.workers.dev
- Repositorio privado de visitas: `dedalo-integraciones/godoy-cruz-visitas` (`visitas.json`)

## Contenido

| Archivo | Uso |
| --- | --- |
| `index.html` | Portada con accesos al directorio, la ruta y el panel |
| `Comercios_Godoy_Cruz.html` | Directorio filtrable de los 517 comercios |
| `Ruta_Godoy_Cruz.html` | Visor de las 25 jornadas, mapa, estados de visita y seguimiento |
| `panel.html` | Panel de Administración de solo lectura para administración |
| `datos-prospectos.json` | Catálogo de comercios que usa el panel |
| `isotipo-b.webp`, `comercios.svg`, `ruta.svg` | Logo e ilustraciones |
| `worker/` | Código fuente del Worker de Cloudflare (se despliega aparte con Wrangler) |

## Roles y acceso

- **Vendedor**: inicia sesión desde «Ruta de visitas». Puede leer y escribir el seguimiento de visitas. La sesión queda abierta en su dispositivo.
- **Administrador**: entra desde «Panel de Administración». Es **solo lectura**: el Worker rechaza cualquier escritura hecha con su sesión.
- **Sin sesión**: la ruta funciona en modo local (guarda en el dispositivo) y permite descargar un CSV de respaldo.

Las contraseñas no están en este repositorio ni en el HTML. Se guardan como hashes PBKDF2 en los secrets del Worker de Cloudflare (`SELLER_HASH`, `ADMIN_HASH`, `SESSION_SECRET` y `GITHUB_TOKEN`). El token de GitHub del Worker es un token fine-grained con permiso de contenidos solo sobre el repositorio privado de visitas.

## Cómo funciona el seguimiento

1. El vendedor registra estado, fecha de visita, producto ofrecido (Cuadra, Icaria o Ambos), próxima visita y observaciones.
2. Los cambios se guardan primero en el dispositivo y se encolan si no hay conexión.
3. Al iniciar sesión o al recuperar conexión, el sitio envía los cambios al Worker.
4. El Worker valida los datos, los combina con el archivo existente y los guarda en `visitas.json` del repositorio privado, usando la API de contenidos de GitHub.
5. El panel de administración consulta ese archivo a través del Worker (solo lectura) y muestra avance por estado, jornada, distrito y rubro, próximas visitas, actividad reciente y la tabla completa de comercios.

Estados comerciales: Pendiente, Visitado, Interesado, Volver, No interesado, Cerrado / Ausente y Cliente concretado.

## Mantenimiento

- Para cambiar las contraseñas, hay que generar hashes nuevos y actualizar los secrets `SELLER_HASH` y `ADMIN_HASH` del Worker; las sesiones abiertas se pueden invalidar cambiando `SESSION_SECRET`.
- Para rotar el acceso a GitHub, se reemplaza el secret `GITHUB_TOKEN` por un token fine-grained nuevo con permiso `Contents: Read and write` únicamente en `godoy-cruz-visitas`.
- El Worker está en `worker/` y se despliega con `wrangler deploy` desde esa carpeta. Los secretos se cargan con `wrangler secret put`.
