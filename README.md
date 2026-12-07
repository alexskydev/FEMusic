# FEMusic — MusicalEvent

Frontend de la tienda de eventos musicales (**MusicalEvent**). Aplicación SPA construida con **Angular 14** y **Angular Material**, orientada a la venta de entradas, gestión de conciertos y reportes administrativos.

---

## Tabla de contenidos

1. [Descripción](#descripción)
2. [Stack tecnológico](#stack-tecnológico)
3. [Requisitos previos](#requisitos-previos)
4. [Instalación y ejecución](#instalación-y-ejecución)
5. [Scripts disponibles](#scripts-disponibles)
6. [Entornos y API](#entornos-y-api)
7. [Proxy local](#proxy-local)
8. [Estructura del proyecto](#estructura-del-proyecto)
9. [Módulos y rutas](#módulos-y-rutas)
10. [Autenticación y seguridad](#autenticación-y-seguridad)
11. [Servicios API](#servicios-api)
12. [Librerías principales](#librerías-principales)
13. [Calidad de código](#calidad-de-código)
14. [Build y despliegue](#build-y-despliegue)
15. [Notas importantes](#notas-importantes)

---

## Descripción

**MusicalEvent** permite a los usuarios:

- Explorar eventos musicales desde el home
- Registrarse, iniciar sesión y recuperar / restaurar contraseña
- Comprar entradas (flujo protegido)
- Administrar su cuenta (historial de compras y cambio de contraseña)
- Acceder a un panel de mantenimiento (roles administrativos) para:
  - Consultar ventas
  - Gestionar eventos (CRUD)
  - Generar reportes (gráficos, PDF y Excel)

La navegación usa **HashLocationStrategy** (`useHash: true`), por lo que las URLs tienen el formato `http://localhost:4200/#/ruta`.

---

## Stack tecnológico

| Tecnología | Versión / detalle |
| --- | --- |
| Angular | 14.2.x |
| Angular Material / CDK | 14.2.x |
| TypeScript | ~4.7 |
| RxJS | ~7.5 |
| Estilos | SCSS |
| Linting | ESLint (`@angular-eslint` 14.0.0) |
| Formato | Prettier + pretty-quick |
| Git hooks | Husky (pre-commit) |
| Tests | Karma + Jasmine |

---

## Requisitos previos

- **Node.js** compatible con Angular 14 (recomendado: Node 14 LTS o 16 LTS)
- **npm** (incluido con Node)
- Angular CLI global (opcional, también puedes usar `npx`):

```bash
npm install -g @angular/cli@14
```

- Backend API disponible (ver sección [Entornos y API](#entornos-y-api)), o configuración mock / proxy

---

## Instalación y ejecución

```bash
# 1. Clonar el repositorio e ingresar al proyecto
cd FEMusic

# 2. Instalar dependencias
npm install

# 3. Levantar el servidor de desarrollo
npm start
```

La app quedará disponible en [http://localhost:4200](http://localhost:4200).

### Otras formas de arranque

```bash
# Desarrollo con proxy hacia backend local (ver proxy.conf.json)
npm run proxy

# Build/serve con environment mock (Postman Mock)
npm run mock
```

---

## Scripts disponibles

Definidos en `package.json`:

| Script | Comando | Descripción |
| --- | --- | --- |
| `start` | `ng serve` | Servidor de desarrollo (default) |
| `proxy` | `ng serve --proxy-config proxy.conf.json` | Desarrollo con proxy HTTP |
| `mock` | `ng s --configuration mock` | Serve con `environment.mock.ts` |
| `build` | `ng build` | Build de producción |
| `build-mock` | `ng build --configuration mock` | Build usando environment mock |
| `watch` | `ng build --watch --configuration development` | Build en modo watch |
| `test` | `ng test` | Suite de pruebas unitarias |
| `lint` | `ng lint` | Análisis estático ESLint |
| `format` | `prettier --write "./src/**/*.{ts,json,html}"` | Formatea el código fuente |
| `prepare` | `husky install` | Configura hooks de Git (post-install) |

---

## Entornos y API

Los archivos de entorno viven en `src/environments/`:

| Archivo | Uso | Variable clave |
| --- | --- | --- |
| `environment.ts` | Desarrollo | `host` → URL base del API |
| `environment.prod.ts` | Producción | `host` → URL base del API |
| `environment.mock.ts` | Mock / Postman | `host` → mock server |

Ejemplo de forma del objeto:

```ts
export const environment = {
  production: false,
  host: 'https://localhost:7000/api'
};
```

Por defecto apunta al API local de **BEMusic** (`https://localhost:7000`). En producción, cambia `environment.prod.ts` a la URL pública de tu API.

Las peticiones HTTP se construyen a partir de `environment.host` desde los servicios en `src/app/commons/services/api/`.

---

## Proxy local

Archivo: `proxy.conf.json`

```json
{
  "/apidemo/*": {
    "target": "http://localhost:8080",
    "secure": false,
    "logLevel": "debug"
  }
}
```

Úsalo con:

```bash
npm run proxy
```

Redirige rutas que empiezan por `/apidemo/` hacia un backend en `http://localhost:8080` (útil para evitar CORS en desarrollo).

---

## Estructura del proyecto

```text
FEMusic/
├── .husky/                  # Hooks de Git (pre-commit)
├── src/
│   ├── app/
│   │   ├── commons/         # Código compartido
│   │   │   ├── components/  # UI reutilizable (header, footer, cards…)
│   │   │   ├── config/      # Constantes de rutas (path-pages.ts)
│   │   │   ├── guards/      # AuthGuard, BuyGuard, MaintenanceGuard…
│   │   │   ├── interceptors/# API e errores HTTP
│   │   │   ├── models/      # Interfaces / modelos locales
│   │   │   ├── services/
│   │   │   │   ├── api/     # Clientes HTTP (user, concerts, sale…)
│   │   │   │   └── local/   # Storage, canal de header, etc.
│   │   │   ├── shared/      # Módulos compartidos de formularios
│   │   │   ├── styles/      # Estilos comunes
│   │   │   ├── util/        # Enums y utilidades
│   │   │   └── validators/  # Validadores de formularios
│   │   ├── pages/           # Páginas / features (lazy load)
│   │   │   ├── home-page/
│   │   │   ├── login-page/
│   │   │   ├── register-page/
│   │   │   ├── recovery-password-page/
│   │   │   ├── restore-password-page/
│   │   │   ├── buy-page/
│   │   │   ├── my-account/
│   │   │   ├── maintenance/
│   │   │   └── not-found-page/
│   │   ├── app.component.*
│   │   ├── app.module.ts
│   │   └── app-routing.module.ts
│   ├── assets/
│   ├── environments/
│   ├── index.html
│   ├── main.ts
│   ├── styles.scss
│   └── ...
├── angular.json
├── package.json
├── proxy.conf.json
├── .eslintrc.json
├── .prettierrc
└── README.md
```

Los componentes se generan **sin tests** por defecto (`skipTests: true` en `angular.json`). El prefijo de selectores es `app`.

---

## Módulos y rutas

Las rutas se centralizan en `src/app/commons/config/path-pages.ts` y se registran en `app-routing.module.ts`.

| Ruta (hash) | Página | Protección |
| --- | --- | --- |
| `/#/` | Home — listado de eventos | Pública |
| `/#/login` | Inicio de sesión | Pública |
| `/#/register` | Registro de usuario | Pública |
| `/#/recovery` | Recuperar contraseña | Pública |
| `/#/restore/:email` | Restaurar contraseña | Pública |
| `/#/buy` | Compra de entradas | `BuyGuard` |
| `/#/my-account` | Mi cuenta | `AuthGuard` |
| `/#/my-account/change-password` | Cambio de contraseña | `AuthGuard` |
| `/#/maintenance` | Panel admin (redirige a compras) | `MaintenanceGuard` + `AuthGuard` |
| `/#/maintenance/buy` | Eventos vendidos | Admin |
| `/#/maintenance/event` | CRUD de eventos | Admin |
| `/#/maintenance/report` | Reportes de ventas | Admin |
| `/#/not-found` | 404 | Pública |
| `**` | Redirección a 404 | — |

La mayoría de páginas usan **lazy loading** (`loadChildren` / `loadComponent`) para reducir el bundle inicial.

---

## Autenticación y seguridad

- **JWT**: se decodifica con `jwt-decode` y se gestiona en servicios locales de storage (`DataUserService`, `LocalStorageService`, etc.).
- **Guards**:
  - `AuthGuard` — exige sesión autenticada
  - `BuyGuard` — controla el acceso al flujo de compra
  - `MaintenanceGuard` — restringe el panel administrativo
  - `FormEventGuard` — protege formularios de eventos en mantenimiento
- **Interceptors**:
  - `api.interceptor.ts` — adjunta headers / token a las peticiones
  - `error-api.interceptor.ts` — maneja errores HTTP de forma centralizada

---

## Servicios API

Ubicación: `src/app/commons/services/api/`

| Carpeta | Responsabilidad |
| --- | --- |
| `user/` | Login, registro, recuperación de contraseña, perfil |
| `home/` | Datos del home / catálogo inicial |
| `concerts/` | Conciertos / eventos |
| `genre/` | Géneros musicales |
| `sale/` | Ventas y compra de entradas |
| `reports/` | Datos para reportes administrativos |
| `demo-cors/` | Utilidad demo relacionada con CORS |

Cada dominio suele incluir:

- `*-api.service.ts` — cliente HTTP
- `*-api-model.interface.ts` — contratos TypeScript de request/response

---

## Librerías principales

### UI y experiencia

| Librería | Uso |
| --- | --- |
| `@angular/material` + `@angular/cdk` | Componentes de UI (forms, tables, dialogs, etc.) |
| `@costlydeveloper/ngx-awesome-popup` | Toasts / notificaciones al usuario |
| `ngx-ui-loader` | Loader global durante peticiones HTTP |

Los estilos del popup se incluyen en `angular.json` y/o `styles.scss`:

```scss
@import 'node_modules/@costlydeveloper/ngx-awesome-popup/styles/theme';
```

### Datos y documentos

| Librería | Uso |
| --- | --- |
| `jwt-decode` | Decodificar tokens JWT |
| `pdfmake` + `pdfmake-wrapper` | Generación de PDF (reportes) |
| `exceljs` + `file-saver` | Exportación a Excel |
| `@swimlane/ngx-charts` | Gráficos estadísticos en reportes |

---

## Calidad de código

### ESLint

Configuración en `.eslintrc.json`. Incluye:

- `@angular-eslint/recommended`
- Procesamiento de templates inline
- Integración con Prettier (`plugin:prettier/recommended`)
- Reglas de selectores (`app` + camelCase / kebab-case)
- Ignora patrones de tests (`*.spec.ts`) cuando aplica

```bash
npm run lint
```

### Prettier

Archivos: `.prettierrc` y `.prettierignore`.

Convenciones principales:

- Comillas simples
- Tabs
- `printWidth: 120`
- Sin trailing commas
- Punto y coma habilitado

```bash
npm run format
```

### Husky + pretty-quick

En cada `git commit`, el hook `.husky/pre-commit` ejecuta:

1. `pretty-quick` solo sobre archivos staged (`.ts`, `.json`, `.html`, `.scss`)
2. `ng lint --fix`

Si el lint falla, el commit se aborta.

---

## Build y despliegue

```bash
# Build de producción
npm run build
```

Salida por defecto: `dist/musical-event/`.

Configuraciones relevantes en `angular.json`:

- **production** — optimización, hashing de archivos y reemplazo por `environment.prod.ts`
- **development** — source maps, sin optimización
- **mock** — reemplazo por `environment.mock.ts`

Puedes servir el build estático con cualquier servidor web (Nginx, IIS, Netlify, etc.). Recuerda que, al usar hash routing, no necesitas rewrite SPA para las rutas internas, pero sí debes apuntar `environment.host` al API correcto del entorno desplegado.

---

## Notas importantes

1. **Versión de Angular**: el proyecto está fijado en Angular 14. Al actualizar dependencias, revisa la compatibilidad (Material, ESLint, ngx-\*, etc.).
2. **API**: el frontend depende de un backend REST. Configura `environment.*.ts` antes de probar login, compras o mantenimiento.
3. **Roles**: el panel `/maintenance` solo es usable con un usuario que pase `MaintenanceGuard`.
4. **CORS**: en local puedes usar `npm run proxy` o habilitar CORS en el backend.
5. **Node**: si `npm install` falla por versión de Node, usa una LTS compatible con Angular 14 (14 o 16).

---

## Licencia

Proyecto privado (`"private": true` en `package.json`).
