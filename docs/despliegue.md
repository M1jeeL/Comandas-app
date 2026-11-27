# Despliegue de MesaPro

Vercel sirve el frontend de `mesapro-front` y reenvía `/api/*` a Render.
NestJS se conecta a PostgreSQL en Supabase mediante Prisma.

## Supabase

1. Crea un proyecto dedicado y desactiva **Enable Data API** en **Integrations → Data API**. MesaPro consulta las tablas desde NestJS y su historial de migraciones usa el esquema `public`.
2. En **Connect**, copia la URI del **Session pooler** (puerto `5432`). Sustituye la contraseña por el valor codificado para URI y añade `?sslmode=require` si la cadena aún no tiene parámetros. Guarda la URI como `DATABASE_URL` en Render.

[Conexión de Prisma a Supabase](https://supabase.com/docs/guides/database/prisma) · [Configuración de Data API](https://supabase.com/docs/guides/api/securing-your-api)

## Render y Vercel

1. Publica los cambios de ambos repositorios en las ramas que instalarán los proveedores. En Vercel, importa `mesapro-front`, selecciona Vite y toma nota del dominio de producción asignado al proyecto. Configura la variable `VITE_API_URL` como `/api` si ya existe en el proyecto.
2. En Render, crea un Blueprint desde `Comandas-app` usando `render.yaml`. Completa `DATABASE_URL` y `FRONTEND_URL`. Este último debe ser el origen HTTPS exacto de producción de Vercel, sin barra final. Render genera `JWT_SECRET`. Para habilitar el asistente puedes añadir `GEMINI_API_KEY` en Render.
3. El arranque en Render aplica las migraciones y carga los planes antes de iniciar NestJS. Comprueba que `https://<backend>.onrender.com/api/health` devuelve HTTP 200 y `database: up`.
4. En la configuración de producción de Vercel, crea `RENDER_API_ORIGIN` con `https://<backend>.onrender.com` y vuelve a desplegar. El frontend usa `/api` por defecto. La cookie de renovación queda restringida a `/api/auth` y al dominio de Vercel.
5. Verifica `https://<frontend>.vercel.app/api/health`, inicia sesión en el frontend, recarga una página protegida y cierra sesión.

El Blueprint declara el plan gratuito. En un plan de Render que admita pre-deploy, puedes mover `npm run db:deploy` al comando de pre-deploy y dejar `npm run start:prod` como único comando de inicio.

[Blueprint de Render](https://render.com/docs/blueprint-spec) · [Configuración de Vercel](https://vercel.com/docs/project-configuration/vercel-ts)
