# Baulaapp · Paquete de despliegue en Vercel
**16 de diciembre de 2026**

Paquete estático de la landing completa, Explorer Web y MVP móvil Expo Web.
La aplicación web del móvil ya está compilada: no se necesitan Node ni Expo para construir estos archivos en Vercel.

## 1. Publicar en la cuenta oficial (recomendado: GitHub)
1. Descomprime el ZIP. Entra en la carpeta que contiene `vercel.json`, `README.md` y `public/`.
2. Crea un repositorio **privado** en el GitHub oficial de Baulaapp, por ejemplo `baulaapp-web`, sin archivos iniciales.
3. Desde esa carpeta, abre una terminal (PowerShell, Git Bash o similar) y ejecuta:
   ```bash
   git init
   git add .
   git commit -m "Baulaapp web: landing, Explorer y MVP mobile"
   git branch -M main
   git remote add origin https://github.com/TU-ORGANIZACION/baulaapp-web.git
   git push -u origin main
   ```
   Sustituye TU-ORGANIZACION por la organización o usuario real; autentícate con tu cuenta oficial.
4. En https://vercel.com/new selecciona el equipo oficial de Baulaapp (no el personal). Importa el repositorio.
5. Usa los siguientes ajustes:
   - Project Name: `baulaapp-web` (o el nombre acordado).
   - Framework Preset: Other.
   - Root Directory: raíz del repositorio.
   - Build Command: vacío / sin build (si aparece un comando, activa Override y déjalo vacío).
   - Install Command: vacío / sin instalación.
   - Output Directory: `public` (también definido en vercel.json).
   - Environment Variables: ninguna obligatoria para este export estático.
6. Pulsa Deploy. Abre el dominio `.vercel.app` que Vercel genere y ejecuta las pruebas de aceptación (sección 3).
7. Solo después de revisar el resultado, en Project Settings > Domains añade baulaapp.com y, si se desea, www.baulaapp.com. En Cloudflare, introduce únicamente los registros DNS exactos que muestre Vercel y valida HTTPS. No borres registros MX/TXT de correo, ni cambies el DNS si otro proyecto sigue sirviendo producción hasta coordinar el cambio.

## 2. Publicar directamente con Vercel CLI (alternativa, no requiere GitHub)
Requiere Node.js y npm instalados.
Desde la carpeta descomprimida:
```bash
npx vercel@latest login
npx vercel@latest
```
Selecciona la **cuenta/equipo oficial de Baulaapp** y crea un proyecto nuevo si no existe el correcto. Confirma Other, sin build, salida public. El comando despliega una vista previa. Verifica el enlace generado y luego publica en producción:
```bash
npx vercel@latest --prod
```
No compartas contraseñas ni tokens. No enlaces sin querer el proyecto personal anterior.

## 3. Rutas y pruebas de aceptación después del despliegue
| Ruta | Qué debe aparecer |
|---|---|
| / | Landing en español; accesos directos Explorer web y Explorer móvil |
| /en.html | Landing en inglés |
| /explorar.html | Explorer Web, mapa, filtros y directorio |
| /mobile/ | MVP Expo Web con su navegación móvil |
| /catalogo.html | Catálogo |
| /catalogo.html?demo=1 | Simulación de consulta al operador |
| /cuaderno.html | BaulaDEX |
| /academia.html | Educación ambiental |
| /impacto.html | Proyectos y propuesta de reinversión |
| /business.html | Operadores fundadores |
| /waitlist.html | Registro de interés |
| /alianzas.html | Alianzas |
| /legal.html | Información legal |
En el móvil abre /mobile/ desde Safari/Chrome; confirma que carga sin pantalla en blanco y que se puede agregar a la pantalla de inicio si el navegador lo admite. Prueba la navegación de ida y vuelta. Revisa también las llamadas externas y los tres formularios Jotform sin enviar datos de prueba no autorizados.

## 4. Estructura
```text
vercel.json
.gitignore
README.md
QA.md
public/
  index.html
  en.html
  explorar.html
  catalogo.html
  cuaderno.html
  assets/
  mobile/
    index.html
    manifest.webmanifest
    worker.js
    _expo/
    assets/
    frames/
```
El hosting sirve únicamente public/. Conserva las rutas y la barra final de /mobile/, porque el manifiesto, los assets y el service worker usan este prefijo.

## 5. Alcance y procedencia
- Basado en el último respaldo local recuperado del sitio completo, `baula-landing-explorer-separados.tgz`, del 16/12/2026. Se constató que incluye los tres productos y 290 archivos en origen. La copia Git del sitio publicado no se pudo recuperar por un error de certificado; no se certifica identidad byte a byte con la publicación 46.
- Se retiró la identidad de hosting anterior y se añadieron enlaces directos en los hero ES/EN y la configuración de Vercel. No se cambió la lógica de los productos.
- El MVP nativo Android/iOS no está incluido como código fuente de Expo: aquí se incluye su exportación web compilada, instalable como PWA cuando el navegador lo permita. El código fuente V6 de Expo fue entregado en un archivo separado anteriormente y no debe asumirse idéntico a esta compilación.
- El despliegue de este ZIP no configura Supabase, autenticación productiva, pagos, Stellar, ni publicación en Google Play/App Store. Los demos y formularios mantienen el alcance previo; no afirmar que existe una transacción real o sincronización de cuentas.
- Los datos guardados en el navegador del dominio anterior no se trasladan automáticamente al nuevo dominio.
- No se realizó un despliegue en Vercel ni se modificó Cloudflare.
- Referencias: https://vercel.com/docs/git · https://vercel.com/docs/cli/deploying-from-cli · https://vercel.com/docs/project-configuration/project-settings
