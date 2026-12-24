# Jheimyd Link-in-Bio (Liquid Glass)

Sistema **link-in-bio** estático, gratuito y escalable con arquitectura **hub-and-spoke**, diseño **Liquid Glass** sobre `#000000`, logos simétricos (`58×58 px` en escritorio y `54×54 px` en móvil), enrutamiento por query string (`?p=musica`) o hash (`#/musica`), **deep linking inteligente**, metadatos Open Graph / Twitter Card dinámicos, favicon SVG inline y panel lateral de edición rápida.

## Estructura del proyecto

```text
jheimyd-link-in-bio/
├── index.html                           # Aplicación completa (Liquid Glass, OG/Twitter, favicon SVG y editor)
├── profiles.json                        # Respaldo exportable de los 3 perfiles (Principal, Música, Proyectos)
├── accounts/
│   ├── principal.json                   # Perfil hub principal (@Jheimyd)
│   ├── musica.json                      # Nicho música
│   └── proyectos.json                   # Nicho proyectos
├── vercel.json                          # Configuración estática y cabeceras para .well-known
├── robots.txt                           # Directiva mínima para buscadores (reemplaza jheimydcolombia.github.io/jheimyd-link-in-bio)
├── sitemap.xml                          # Mapa del sitio para hub y sub-perfiles (reemplaza jheimydcolombia.github.io/jheimyd-link-in-bio)
├── .well-known/
│   ├── apple-app-site-association       # Plantilla iOS (solo para app nativa propia)
│   └── assetlinks.json                  # Plantilla Android (solo para app nativa propia)
└── README.md
```

## Subir desde terminal en segundos (`git`)

1. Crea el repositorio público vacío **`jheimyd-link-in-bio`** en GitHub (sin README ni licencia).
2. Abre una terminal dentro de esta carpeta descomprimida y ejecuta:

```bash
git init
git add .
git commit -m "Versión inicial Jheimyd Link-in-Bio"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/jheimyd-link-in-bio.git
git push -u origin main
```

*(Reemplaza `TU-USUARIO` por tu usuario de GitHub.)*

## Publicar gratis en GitHub Pages

1. En tu repositorio `jheimyd-link-in-bio`, ve a **Settings → Pages → Build and deployment**.
2. Elige **Deploy from a branch**, rama **`main`**, carpeta **`/ (root)`** y pulsa **Save**.
3. Tu página quedará en línea en `https://TU-USUARIO.github.io/jheimyd-link-in-bio/`.

## Publicar gratis en Vercel

1. Entra a [vercel.com](https://vercel.com) e inicia sesión con GitHub.
2. Haz clic en **Add New → Project** e importa tu repositorio `jheimyd-link-in-bio`.
3. Deja *Framework Preset* en **Other** (no requiere build) y pulsa **Deploy**.
4. Vercel leerá `vercel.json` automáticamente y servirá el sitio con HTTPS gratuito.

## Nota sobre Netlify

Si planeabas usar Netlify, ten en cuenta que el equipo **Jh Dd’s team** agotó su límite mensual de 300 créditos (ciclo 5 de diciembre – 4 de enero) y tiene los despliegues de producción en pausa. **GitHub Pages** y **Vercel** son las opciones gratuitas recomendadas para publicar de inmediato.

## Checklist rápido de lanzamiento

- [ ] Reemplazar las URLs provisionales de **YouTube, Spotify, SoundCloud y TikTok** (y verificar `@Jheimyd` en Instagram) por tus enlaces reales.
- [ ] Abrir `index.html`, pulsar **Editar** (esquina superior derecha) y subir tu **foto o GIF real** para el avatar y las miniaturas de cada plataforma.
- [ ] Pulsar **Exportar JSON** (o **Descargar JSON**) y pegar el contenido en `DEFAULT_PROFILES` dentro de `index.html` y en `profiles.json` antes de hacer `git push`.
- [ ] Reemplazar `https://jheimydcolombia.github.io/jheimyd-link-in-bio` en `robots.txt` y `sitemap.xml` por tu URL pública final (por ejemplo, GitHub Pages, Vercel o dominio propio).
- [ ] Probar los enlaces desde un celular iOS/Android para confirmar el fallback web y el deep linking de cada app.
- [ ] Compartir la URL en WhatsApp, Instagram o TikTok para verificar la vista previa limpia (título, descripción y color de tema `#000000`).

## Nota sobre `.well-known`

`apple-app-site-association` y `assetlinks.json` solo se usan si en el futuro publicas **tu propia app nativa** en iOS/Android vinculada a tu dominio. Para abrir apps de terceros (Instagram, YouTube, Spotify, SoundCloud, TikTok) el sistema usa el enrutador JS con esquemas nativos e `intent://` en Android con fallback automático a la web.
