# CLAUDE.md

Este archivo proporciona contexto para asistentes de IA (Claude Code y otros) que trabajen en este repositorio.

## Descripción del proyecto

**agentsplace** es un proyecto Node.js actualmente en fase de configuración inicial. Aún no existe código de aplicación — el repositorio contiene únicamente el andamiaje base. Al contribuir, establece patrones coherentes con las convenciones descritas a continuación.

## Estructura del repositorio

```
agentsplace/
├── .github/
│   └── workflows/
│       └── actions.js.yml   # Pipeline de CI (Node.js 14/16/18)
├── .gitignore               # Ignorados estándar de Node.js
├── README.md
└── CLAUDE.md                # Este archivo
```

A medida que el proyecto crezca, se esperan directorios como:
- `src/` — código fuente de la aplicación
- `tests/` o `__tests__/` — archivos de pruebas
- `dist/` o `build/` — salida compilada (ignorada por git)

## Gestor de paquetes

Usar **npm**. El flujo de CI usa `npm ci` para las instalaciones. No usar yarn ni pnpm salvo decisión explícita.

- Instalar dependencias: `npm install`
- Instalación limpia (CI): `npm ci`
- Ejecutar pruebas: `npm test`
- Compilar: `npm run build`

## CI/CD

Flujo de GitHub Actions en `.github/workflows/actions.js.yml`:

- **Disparadores:** push o PR apuntando a `main`
- **Versiones de Node probadas:** 14.x, 16.x, 18.x (matriz)
- **Pasos:** `npm ci` → `npm run build --if-present` → `npm test`

Todos los PRs deben pasar la CI antes de fusionarse. Al agregar un `package.json`, asegurarse de que `npm test` y `npm run build` estén definidos.

## Flujo de desarrollo

1. Crear rama desde `main` para todos los cambios
2. Abrir un pull request apuntando a `main`
3. La CI debe pasar antes de fusionar
4. Usar nombres de rama descriptivos con prefijos: `feature/`, `fix/`, `chore/`

## Mensajes de commit

Usar frases imperativas cortas en tiempo presente:
- `Add user authentication module`
- `Fix null check in token validation`
- `Update CI to Node 20`

## Variables de entorno

Los archivos `.env` están ignorados por git. Usar `.env.example` para documentar las variables requeridas sin sus valores. Nunca hacer commit de secretos.

## Agregar package.json

Al inicializar `package.json`, incluir como mínimo:

```json
{
  "scripts": {
    "test": "...",
    "build": "..."
  }
}
```

Ambos scripts son referenciados por la CI. El paso de build es opcional (`--if-present`), pero `npm test` no debe salir con código distinto de cero a menos que las pruebas genuinamente fallen.

## Pruebas

Aún no se ha elegido un framework de pruebas. Al agregar uno, preferir **Jest** para proyectos Node.js. Colocar las pruebas junto a los archivos fuente o en un directorio `tests/`. Apuntar a una cobertura significativa sobre la lógica de negocio.

## Estilo de código

Aún no hay linter configurado. Al agregar uno, usar **ESLint** con una configuración estándar. Se recomienda formatear con **Prettier**. Agregar ambos al flujo de CI una vez configurados.

## Notas para asistentes de IA

- Este repositorio es incipiente — evitar asumir que los archivos existen sin verificarlo antes
- Preferir `npm` para todas las operaciones de paquetes
- No hacer push directamente a `main`; siempre usar una rama de trabajo y un PR
- Mantener los commits enfocados; un cambio lógico por commit
- Si `package.json` no existe, no ejecutar comandos `npm` que lo requieran
