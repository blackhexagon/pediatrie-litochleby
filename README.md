# Pediatrie Litochleby

Web dětské ordinace Pediatrie Litochleby – https://pediatrielitochleby.cz

Astro 7, TypeScript, Tailwind CSS 4.

## Vývoj

Potřeba Node ≥ 22.12 a pnpm.

| Příkaz            | Popis                                |
| :---------------- | :----------------------------------- |
| `pnpm install`    | Instalace závislostí                 |
| `pnpm dev`        | Dev server na `localhost:4321`       |
| `pnpm build`      | Typová kontrola a build do `./dist/` |
| `pnpm build:temp` | Build bez typové kontroly            |
| `pnpm preview`    | Náhled produkčního buildu            |
| `pnpm gen`        | Nová komponenta (Plop)               |

## Obsah

Většina obsahu (aktuality, kontakty, ordinační hodiny, navigace) je v `config.ts`. Stránky jsou v `src/pages/`, komponenty v `src/components/`, styly v `src/styles/global.css`.

## Nasazení

Push do `master` spustí GitHub Actions, které web sestaví a nasadí na GitHub Pages.
