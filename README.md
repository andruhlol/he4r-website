# HE4R — sitio web público

Sitio estático de HE4R para Cloudflare Pages: landing page y política de privacidad. No tiene build, dependencias, cookies, analítica ni scripts; se publica tal cual desde la raíz del repositorio.

## Páginas

- `/` → `index.html`
- `/privacy` → `privacy.html` (Cloudflare Pages sirve URLs limpias por defecto)
- `404.html` → página de error personalizada

## Estructura

```text
index.html              Landing page
privacy.html            Política de privacidad
styles.css              Estilos compartidos (sin fuentes ni recursos externos)
404.html                Página 404
_headers                Cabeceras de seguridad y CSP para Cloudflare Pages
_redirects              Evita publicar README.md y .gitignore como páginas
robots.txt
sitemap.xml
assets/
  he4r-wordmark.png     Logotipo de HE4R (copiado de la app)
  favicon.svg
  og-image.png          Imagen para compartir en redes (1200×630)
```

## Desarrollo local

Abre `index.html` en un navegador o sirve la carpeta con cualquier servidor estático. Para probar rutas limpias como `/privacy`:

```powershell
npx wrangler pages dev . --port 8788
```

Abre `http://127.0.0.1:8788/` y `http://127.0.0.1:8788/privacy`.

## Despliegue en Cloudflare Pages (plan gratuito)

Estado actual: publicado en `https://he4r.pages.dev/` con integración GitHub y despliegue automático desde `main`.

Opción A — integración con GitHub (recomendada, despliegue automático):

1. Crear el repositorio público `andruhlol/he4r-website` y subir este contenido a `main`.
2. En Cloudflare Dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
3. Seleccionar el repositorio `andruhlol/he4r-website`.
4. Configuración de build:
   - Framework preset: `None`
   - Build command: *(vacío)*
   - Build output directory: `/`
5. Guardar y desplegar. El nombre del proyecto debe ser `he4r` para obtener `https://he4r.pages.dev`.
6. Cada push a `main` se despliega automáticamente.

Opción B — subida directa:

```powershell
npx wrangler pages deploy . --project-name=he4r
```

## Verificación posterior

```powershell
curl.exe -I https://he4r.pages.dev/
curl.exe -I https://he4r.pages.dev/privacy
```

Comprobar sin sesión iniciada: portada, política, enlaces internos, navegación móvil, cabeceras de seguridad y que no se sirve ningún archivo de la app ni credenciales.

## Google Cloud Console (manual, tras publicar)

Proyecto `the-field-439906-t7` → **Google Auth Platform**:

1. **Branding** → *Homepage URL*: `https://he4r.pages.dev/`
2. **Branding** → *Privacy policy URL*: `https://he4r.pages.dev/privacy`
3. **Branding** → *Authorized domains*: añadir el dominio que corresponda.
   - `pages.dev` es un dominio compartido de Cloudflare, no un dominio propio verificado; Google puede rechazarlo o exigir un dominio propio.
   - Para usar un dominio propio (por ejemplo `he4r.example.com`), añadirlo en Cloudflare Pages → Custom domains, verificar la propiedad en Google Search Console y añadirlo en *Authorized domains*. Actualizar entonces las URLs canónicas y las de esta política.
4. Guardar y comprobar que **Publicar app** se habilita; revisar que los scopes sigan siendo solo `openid`, `email` y `drive.file`.

No se deben cambiar Client IDs, secretos, scopes ni el flujo OAuth de la app para publicar.

## Datos de la política

- Fecha de última actualización: 24 de diciembre de 2026.
- Contacto de privacidad: `andresmarzan2@gmail.com` (confirmado por el responsable del proyecto).
- La política se basa en la implementación real de `he4r-sync` a fecha 2026-12-24. Si cambia el comportamiento de la app (por ejemplo, se aplica la opción Wi‑Fi only, cambia el almacenamiento de tokens en Android o se añade telemetría), hay que actualizar `privacy.html` y la fecha.
