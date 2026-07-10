# Casa Miga

Demo de una landing para una cafetería ficticia de Lomas de Zamora, creada para mostrar el tipo de sitios que puede desarrollar Pablolabs.

## Stack

- Astro
- TypeScript
- Tailwind CSS 4
- Fuentes locales con Fontsource
- JavaScript liviano para el menú, el estado del local y las animaciones al hacer scroll

## Desarrollo

```bash
pnpm install
pnpm dev
```

La web queda disponible en `http://localhost:4321`.

## Comandos

```bash
pnpm dev      # servidor de desarrollo
pnpm check    # chequeo de Astro y TypeScript
pnpm build    # build de producción
pnpm preview  # vista previa del build
pnpm validate:artifact # chequeo de tipos y componentes Astro
```

## Deploy en Cloudflare Pages

Configurá el proyecto con:

- **Build command:** `pnpm build`
- **Build output directory:** `dist`
- **Node.js version:** `22.13.0` o superior

No requiere un Worker ni un adaptador de servidor: es un sitio Astro estático.

La dirección, el teléfono, las reseñas y la marca Casa Miga son ficticios. El mapa apunta a una ubicación real de Lomas de Zamora solamente con fines demostrativos.
