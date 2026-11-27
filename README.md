# Portafolio Web — Zstephanie Rodríguez

Portafolio profesional de **Zullymar Stephanie Rodríguez**, productora de contenido digital, diseñadora y social media manager. Es una SPA hecha con **React 19**, **Vite 8** y **Tailwind CSS 4**, cuyos proyectos se administran desde **Sanity CMS**.

| | |
| --- | --- |
| **Sitio en producción** | [https://soyzs.com](https://soyzs.com) |
| **Panel de administración (Sanity Studio)** | [https://studio.soyzs.com](https://studio.soyzs.com) (requiere una cuenta autorizada en Sanity) |

---

## Funcionalidades

- Portada, listado de proyectos, experiencia, formación y habilidades en una sola página con navegación por secciones y menú móvil.
- Página de detalle por proyecto en `/proyectos/:slug`, con tres formatos de publicación: **imagen única**, **carrusel** y **reel (video vertical)**.
- Material extra por proyecto: versiones del logo, galería tipo Instagram y manual de marca en PDF.
- Animaciones con Framer Motion y tipografías autoalojadas (Inter y Playfair Display).
- Página 404 propia.

## Stack

| Capa | Tecnología |
| --- | --- |
| UI | React 19 + React Router 7 |
| Build / dev server | Vite 8 con `@vitejs/plugin-react` |
| Estilos | Tailwind CSS 4 (`@tailwindcss/vite`) |
| Animaciones | Framer Motion 12 |
| Contenido | Sanity (`@sanity/client`, `@sanity/image-url`) |
| Hosting | Vercel (dos proyectos: frontend y Studio) |
| Dominio / DNS | `soyzs.com` (Cloudflare) |

## Arquitectura

El repositorio es un monorepo con dos aplicaciones que se despliegan por separado en Vercel:

```text
portafolio-zstephanie/
├── src/                      # Frontend público (Vite + React)
│   ├── components/           # Header, Hero, Proyectos, Timeline, Skills, Footer, MobileMenu...
│   ├── pages/                # ProjectDetail, NotFound
│   ├── data/content.js       # Navegación, texto del hero, experiencia, formación y habilidades
│   ├── client.js             # Cliente de Sanity (lectura pública)
│   └── App.jsx               # Rutas
├── public/                   # Estáticos (favicon, imagen del hero)
├── sanity/                   # Sanity Studio (proyecto independiente)
│   ├── schemaTypes/project.js  # Esquema "Proyectos"
│   └── sanity.config.js
├── index.html                # Metadatos SEO / Open Graph
└── vite.config.ts
```

- **Frontend (`/`)**: lee los proyectos desde la API/CDN de Sanity (dataset `production`). Los textos de experiencia, formación y habilidades se editan en `src/data/content.js`.
- **CMS (`sanity/`)**: Studio desplegado como proyecto aparte en `studio.soyzs.com`. Desde ahí se crean y editan los proyectos.

### Modelo de contenido (`project`)

| Campo | Descripción |
| --- | --- |
| `title`, `slug` | Título y URL del proyecto (obligatorios) |
| `description` | Copy del proyecto |
| `mediaType` | `image`, `carousel` o `reel` |
| `mainImages` | Imágenes principales (una o varias) |
| `reelVideo` | Video MP4 vertical (solo para `reel`) |
| `logos` | Versiones del logo |
| `gallery` | Galería de imágenes para la cuadrícula final |
| `brandManual` | Manual de marca en PDF |

## Desarrollo local

**Requisitos:** Node.js 20.19+ o 22.12+ (los pide Vite 8) y npm o pnpm.

```bash
# Frontend
npm install
npm run dev          # servidor de desarrollo
npm run build        # build de producción en dist/
npm run preview      # sirve el build localmente

# Sanity Studio
cd sanity
npm install          # o pnpm install
npm run dev
```

## Configuración de Sanity

- El `projectId` y el `dataset` están definidos en `src/client.js` y en `sanity/sanity.config.js`. Si cambias de proyecto de Sanity, actualiza ambos archivos.
- **Orígenes CORS permitidos** en Sanity: `https://soyzs.com` y `https://www.soyzs.com` (lectura pública), y `https://studio.soyzs.com` (con credenciales, para la autenticación del Studio). Si pruebas en local, agrega `http://localhost:5173`.

## Despliegue en Vercel

| Ajuste | Frontend | Studio |
| --- | --- | --- |
| Root Directory | `/` | `sanity` |
| Framework Preset | Vite | Otro |
| Build Command | `npm run build` | `npm run build` |
| Output Directory | `dist` | `dist` |

Cada `push` a `main` genera un nuevo despliegue.

### Notas

- Mantén **un solo gestor de paquetes** por aplicación. Si hay `pnpm-lock.yaml` y `package-lock.json` a la vez, Vercel elige uno y el otro queda desactualizado.
- Vite 8 requiere Node 20.19+ / 22.12+; configura esa versión en Vercel (Settings → Build and Deployment → Node.js Version).
- No actives `pnpm.supportedArchitectures` ni equivalentes: impiden instalar los binarios nativos de Linux que necesita Vercel.

## Licencia

Proyecto privado. Todos los derechos reservados.