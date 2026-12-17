# Linktree espejo

## Google Analytics 4

La etiqueta `G-Y3D0K1612Y` se incluye una vez por página de contenido en compilaciones de producción; no se carga con `npm run dev`.
`src/components/GoogleAnalytics.astro` y `public/analytics.js` registran visitas, `click_whatsapp`, `click_instagram`,
`select_item` (selección de producto) y `view_item` (página de producto). El clic en WhatsApp del diálogo incluye el producto seleccionado,
sin enviar el número ni el mensaje del enlace como parámetros del evento. Un clic representa intención de contacto, no una solicitud completada.
Actualmente no hay formulario de solicitudes. La procedencia Google se consulta en Adquisición de tráfico de GA4.
Después de publicar, abrir el sitio y comprobar las visitas y eventos en Tiempo real de Google Analytics.

Sitio público de ClickTap y páginas de enlaces para negocios, construido con Astro y TypeScript.

## Desarrollo local

Requiere Node.js 22.12 o superior.

```bash
npm install
npm run dev
```

## Comprobación de producción

```bash
npm run build
npm run preview
```

La compilación ejecuta las pruebas de datos, la comprobación de tipos y las pruebas de las páginas generadas.
Rechaza títulos vacíos, direcciones inválidas, protocolos distintos de HTTPS, credenciales en enlaces y recursos internos inexistentes.
Para ejecutar solo las pruebas de datos: `npm test`.

El contenido de los negocios vive en `src/data/site.ts`. El logo que usa 7E Barber Shop es `public/logo-7e-barber-shop.webp`.
Los botones de WhatsApp se construyen con las constantes de teléfono y mensaje de cada negocio; los demás destinos se editan en `links`.

La dirección principal de 7E es `/7E-barber-shop`. Cloudflare aplica `public/_redirects` para llevar
`/7e-barber-shop` y `/7e-barber-shop/` a la dirección principal. En desarrollo y en `npm run preview`, usar `/7E-barber-shop`;
las redirecciones de `_redirects` se aplican en Cloudflare. Así la compilación local evita rutas que solo difieren en mayúsculas.

La página 404 evita que Cloudflare muestre la portada para direcciones de negocios inexistentes.
Los logos de Marley y Doña Flor usan WebP y favicons pequeños. El menú de La Dinastía China muestra
versiones livianas; al tocar cada imagen se abre el JPG original en tamaño completo.

Las especificaciones y decisiones del proyecto se mantienen en `C:\Users\murde\Desktop\SecondBrain\Proyectos\Linktree espejo`.

## Publicación en Cloudflare Workers

En Workers Builds, usar `npm run build` como comando de compilación y `npx wrangler deploy` como comando de publicación.
`wrangler.jsonc` publica los archivos estáticos de `dist` y configura la página 404.
Esta configuración evita que Wrangler agregue automáticamente el adaptador de Cloudflare y vuelva a compilar en otra estructura.
El sitio estático no necesita ese adaptador.

## Página de Barbería CJ

La página principal de Barbería CJ está disponible en `/barberia-cj` (con acceso rápido en `/cj`).
Sus datos se gestionan en `src/data/barberia-cj.ts`.

- **Horarios detallados**: Lun-Vie (10:30 a 19:30), Sábado (11:00 a 19:00), Domingo (11:30 a 17:30).
- **Medios de pago**: Efectivo, débito y transferencia.
- **Canales oficiales**: WhatsApp directo con mensaje predefinido, Instagram oficial y Facebook oficial.
- **Reseñas y Cómo llegar**: Enlaces directos a Google Maps para Janequeo 1501, 2do piso, Concepción.
- **Sección de Barberos (Equipo)**: Muestra las tarjetas interactivas de los barberos asociados (como Ignacio Parada) permitiendo a los clientes acceder directamente a su perfil personal.

## Página personal de un barbero

La página de Ignacio Parada está disponible en `/ignacio-parada` y `/barbero`. Sus datos se editan en
`src/data/barber.ts`. Reutiliza el componente `LinkPage.astro` y los estilos
`global.css`. `/barbero` redirige a `/ignacio-parada/`.

- WhatsApp abre un chat con un mensaje para consultar horarios. No crea ni confirma reservas.
- Instagram es el canal activo y abre el perfil `ignaciobarberoo0` para enviarle un DM desde el botón Mensaje.
- La ubicación y las reseñas corresponden a la barbería, con enlaces independientes.
