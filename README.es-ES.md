

# supabase-auth-helpers-astro

`supabase-auth-helpers-astro` es un paquete de NPM que proporciona funciones de utilidad de autenticación para integrar la autenticación de Supabase de manera perfecta en aplicaciones del framework Astro.
La mayor parte del código se originó en [Supabase Auth Helpers / NextJS](https://github.com/supabase/auth-helpers)

## Características

- Crear instancias del cliente de Supabase para diferentes escenarios dentro del framework Astro.
- Simplificar los flujos de trabajo de autenticación y autorización con Supabase.
- Funciones reutilizables para componentes del lado del cliente, componentes del lado del servidor y renderizado de rutas del lado del servidor.

## Instalación

Esta biblioteca admite las siguientes versiones de herramientas:

- Node.js: `^16.15.0`

Para instalar el paquete, puedes usar pnpm:

```bash
pnpm install supabase-auth-helpers-astro
```

Para instalar el paquete, puedes usar npm:

```bash
npm install supabase-auth-helpers-astro
```

O con yarn:

```bash
yarn add supabase-auth-helpers-astro
```

## Uso

Primero, define las variables de entorno:

```bash
# Find these in your Supabase project settings > API
# Client Side
PUBLIC_SUPABASE_URL=https://your-project.supabase.co
PUBLIC_SUPABASE_ANON_KEY=your-anon-key
# Server Side
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your-anon-key
```

Si es necesario, agregar renderizado del lado del servidor

```js
// astro.config.mjs
import { defineConfig } from "astro/config";

// https://astro.build/config
export default defineConfig({
  output: "server",
});
```

Aquí tienes un ejemplo de cómo puedes usar el paquete en tu aplicación Astro:

```javascript
import { AstroCookies } from "astro";
import {
  createClientComponentClient,
  createServerComponentClient,
  createServerRouteClient,
  createServerMiddlewareClient
} from "supabase-auth-helpers-astro";

// Example usage of createClientComponentClient
export const clientComponentClient = () =>
  createClientComponentClient({
    supabaseUrl: import.meta.env.PUBLIC_SUPABASE_URL,
    supabaseKey: import.meta.env.PUBLIC_SUPABASE_ANON_KEY,
  });


// Example usage of createServerComponentClient could also be on routes
export const serverComponentClient = (cookies: AstroCookies) =>
  createServerComponentClient(
    {
      cookies,
    },
    {
      supabaseUrl: import.meta.env.SUPABASE_URL,
      supabaseKey: import.meta.env.SUPABASE_ANON_KEY,
    },
  );

// Example usage of createServerRouteClient I recommed to use (createServerComponentClient)
export const serverRouteClient = (cookies: AstroCookies) =>
  createServerRouteClient(
    {
      cookies,
    },
    {
      supabaseUrl: import.meta.env.SUPABASE_URL,
      supabaseKey: import.meta.env.SUPABASE_ANON_KEY,
    },
  );

// Example usage of createServerMiddlewareClient could also be on routes
export const serverMiddlewareClient = (req: Request, res: Response) =>
  createServerMiddlewareClient(
    {
      request: req,
      response: res,
    },
    {
      supabaseUrl: import.meta.env.SUPABASE_URL,
      supabaseKey: import.meta.env.SUPABASE_ANON_KEY,
    },
  );
```

Cualquier persona que utilice SSR necesita tener un middleware para renovar los tokens en `src/middleware.ts`:
```ts
import { defineMiddleware } from "astro:middleware";

// `context` and `next` are automatically typed
export const onRequest = defineMiddleware(async (context, next) => {
  const res = await next();
  const supabase = createServerMiddlewareClient(
    {
      request: req,
      response: res,
    },
    {
      supabaseUrl: import.meta.env.SUPABASE_URL,
      supabaseKey: import.meta.env.SUPABASE_ANON_KEY,
    },
  );
  await supabase.auth.getSession();
  return res;
});
```

Para ejemplos de uso más detallados y opciones de configuración, consulta la documentación oficial.

## Licencia

Este proyecto tiene licencia bajo la [Licencia MIT](link-to-license).
