# RussiaHistory.org

An interactive digital reference for Russian history, spanning the pre-state period through the modern era. Built as a structured, citation-oriented reading and exploration platform with interactive dynasty genealogy trees, historical map datasets, and chapter-based MDX content.

Live demo: https://russian-history-kappa.vercel.app

## Features

- Structured historical chapters organized in MDX and validated schemas
- Interactive Rurikid and Romanov genealogy trees with lineage highlighting and dynasty switching
- Historical map JSON datasets (such as Kievan Rus 1050 and Muscovy 1500)
- Reader shell built with reduced-motion accessibility and clean typography

## Tech Stack

- Next.js 15 (App Router)
- TypeScript
- Tailwind CSS 4
- Framer Motion
- Zod schemas
- pnpm

## Local Development

```bash
pnpm install
pnpm dev
```

## Project Structure

- `app/` - Next.js App Router pages and layouts
- `components/` - Reader UI, genealogy tree, maps, and navigation components
- `content/` - Historical MDX chapters and reference content
- `data/` - Structured JSON data for dynasties, maps, and Zod schemas
- `design-artifacts/` - Architecture notes and visual asset planning documents

## Development Note

This project was developed with AI-assisted coding workflows, with human direction, editorial review, and iterative testing.
