# Landing TiData

Landing estático con **Astro**, **React** y **Sass**. Arquitectura por “screaming” (organización por dominio/feature).

## Requisitos

- **Node.js 18.20.8+** (recomendado 20.x o 22.x para Astro 5)
- npm (o pnpm/yarn)

Si usas Node 16, actualiza a Node 18 o superior (por ejemplo con [nvm](https://github.com/nvm-sh/nvm) o [fnm](https://github.com/Schniz/fnm)).

## Instalación y ejecución en local

```bash
# Instalar dependencias
npm install

# Desarrollo (servidor local con recarga)
npm run dev

# Build de producción
npm run build

# Vista previa del build
npm run preview
```

Tras `npm run dev`, abre en el navegador la URL que muestre la terminal (por defecto `http://localhost:4321`).

## Estructura del proyecto (screaming)

```
src/
├── features/          # Dominios / casos de uso
│   ├── landing/       # Hero, secciones del landing
│   └── layout/        # Header, Footer
├── layouts/           # Layouts base (BaseLayout.astro, SEO)
├── pages/             # Rutas Astro (index.astro, etc.)
├── shared/            # Código compartido (UI, utils, hooks)
└── styles/            # Sass global y variables
```

- **features/** – Componentes y lógica por “grito” del negocio (landing, layout).
- **layouts/** – Envoltura HTML común y meta SEO.
- **pages/** – Páginas estáticas que componen features y layouts.
- **shared/** – Componentes reutilizables y utilidades.
- **styles/** – Variables y estilos globales (Sass).

## Repositorio en GitHub

Los **commits y los push/pull request los haces tú**. El historial del repo debe reflejar todo el trabajo (manual y el que se vaya generando aquí).

### Crear el repo y conectar este proyecto

1. **Crear el repositorio en GitHub**
   - En tu cuenta de GitHub: **New repository**.
   - Nombre sugerido: `landing-tidata` (o el que prefieras).
   - No inicialices con README, .gitignore ni licencia si este proyecto ya tiene.

2. **Inicializar Git en este proyecto (si aún no está)**

   Desde la raíz del proyecto (por ejemplo `GoTech`):

   ```bash
   git init
   git add .
   git commit -m "chore: proyecto inicial Astro + React + Sass, arquitectura screaming"
   ```

3. **Conectar con el remoto y subir**

   Sustituye `TU_USUARIO` y `landing-tidata` por tu usuario y nombre del repo:

   ```bash
   git remote add origin https://github.com/TU_USUARIO/landing-tidata.git
   git branch -M main
   git push -u origin main
   ```

A partir de aquí, cada cambio que quieras guardar en el historial:

- `git add .` (o los archivos que toquen)
- `git commit -m "mensaje"`
- `git push`

## Notas

- **SEO**: `BaseLayout.astro` recibe `title`, `description` y `keywords` para meta tags y canonical.
- **Sass**: Variables en `src/styles/_variables.scss`; se inyectan en todos los `.scss` vía `astro.config.mjs`.
- **React**: Para islas React, crea componentes en `src/` y usa la directiva `client:*` donde haga falta.
- **Commits**: En este flujo, solo tú haces commit y push; el asistente no ejecuta git ni sube cambios.
