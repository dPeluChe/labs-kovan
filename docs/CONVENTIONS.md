# Convenciones de labs-kovan

Este repo es el piloto y ya no recibe features nuevas. Aquí solo se resume lo que ya dicen
[AGENTS.md](../AGENTS.md) y la sección "Convenciones" y "Design system" de [README.md](../README.md);
si algo difiere, ganan ellos. No hay `CLAUDE.md`.

## Tamaño de archivo

No encontré una regla de 400 líneas en `AGENTS.md`, `README.md` ni `eslint.config.js`. Los otros repos de
Kovan la tienen (`kovan-app` por escrito, `kovan-backend` por lint); aquí no se aplica ni se hace cumplir.

## Componentes reutilizables, sin duplicar

- Los primitivos del design system son obligatorios (`StickyHeader`, `EmptyState`, `ContextMenu`,
  `MobileModal`, `moduleColor()`, entre otros en `src/components/ui/`); el markup en línea que los duplica
  se rechaza en revisión (`AGENTS.md`).
- Modales con `MobileModal`; confirmaciones destructivas con `useConfirmModal`, no `window.confirm`;
  tabs con `AnimatedTabs` y un `layoutId` único por página.
- Los colores por módulo salen de `src/lib/moduleColors.ts`.

## Re-renders

No hay una regla escrita sobre re-renders. Lo que hay: páginas con `React.lazy()` y `Suspense`, providers en
`src/app/AppProviders.tsx` en un orden fijo, y un gate `doctor:check` (react-doctor) en CI.

## Backend (Convex)

- Toda función que toca datos de una familia exige `sessionToken` y `requireFamilyAccessFromSession`
  (`convex/README.md`). `REVIEW-AUTH` lista 13 funciones que no lo cumplen.
- Módulos grandes partidos en subcarpetas con un barrel `<módulo>.ts`.
- Una tool nueva se registra una vez en `convex/lib/agent/index.ts` y sirve al agente y a `POST /mcp`.

## Idioma

Texto de interfaz en español de México.

## Docs

Tareas solo en `docs/TASK_TODO.md` (nunca en README ni CHANGELOG); lo terminado pasa a
`docs/TASK_COMPLETED/YYMM.md`; las funcionalidades se anotan con fecha en `CHANGELOG.md`. Los reviews van en
`docs/REVIEWS/`.

## Puertas

`npm run lint`, `npm run test`, `npm run build` y `npm run doctor:check`. `convex/` no pasa por ninguna
puerta de tipos: tras tocarlo, corre `npx tsc --noEmit -p convex/tsconfig.json`.
