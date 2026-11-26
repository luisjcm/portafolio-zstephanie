Portafolio Web — Zstephanie Rodríguez

Portafolio profesional de Zullymar Stephanie Rodríguez (Productora de Contenido Digital, Diseñadora y Social Media Manager), desarrollado con React, Vite, Tailwind CSS y gestionado mediante Sanity CMS.

🌐 Entornos y URLs

Sitio Web en Producción: https://soyzs.com

Panel Administrativo (Sanity Studio): https://studio.soyzs.com (requiere iniciar sesión con cuenta autorizada en Sanity)

🏗️ Arquitectura y Despliegue

El repositorio funciona como un monorepo con dos aplicaciones desplegadas de forma independiente en Vercel y gestionadas bajo Cloudflare DNS:

Frontend Público (/): Aplicación SPA construida con Vite + React + Tailwind CSS que consume los datos públicos desde la API/CDN de Sanity (dataset: production).

CMS (sanity/): Instancia de Sanity Studio desplegada como proyecto separado en Vercel bajo el subdominio studio.soyzs.com para la gestión de proyectos, experiencia y contenido multimedia.

💻 Desarrollo Local

Requisitos previos

Node.js 20+ y pnpm (o npm)

1. Ejecutar el Frontend

pnpm install
pnpm dev


2. Ejecutar Sanity Studio en local

cd sanity
pnpm install
pnpm dev


🔒 Notas de Configuración (CORS y Variables)

Orígenes CORS permitidos en Sanity: https://soyzs.com, https://www.soyzs.com (lectura pública) y https://studio.soyzs.com (con credenciales habilitadas para autenticación del Studio).

Las variables de entorno (VITE_SANITY_PROJECT_ID, VITE_SANITY_DATASET) se gestionan directamente en la configuración del proyecto en Vercel y en el archivo .env local (ignorado por Git).