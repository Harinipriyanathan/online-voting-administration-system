# VotePanel — Architecture & Design

## Product architecture
- Cloud Web project: React + TypeScript + Vite frontend; Express/tRPC server; Drizzle ORM on managed MySQL.
- Dashboard data operations are exposed through tRPC and persisted in a dedicated `elections` table. Voter and candidate views use transparently labeled demo records until those entities are backed by dedicated database workflows.
- All browser routes remain within the supplied Wouter app; `/manus-routes.json` enumerates the stable dashboard entry route.
- Responsive dashboard, client-side navigation, accessible modal forms, search and filters. Keep demo/sample records explicitly identified as illustrative; do not claim legal/security certification or production voting readiness.

## Design
**Selected direction: Civic editorial / contemporary Swiss administration.**

- **Design movement:** Editorial civic-tech, inspired by contemporary public-service publications and precise Swiss information design.
- **Core principles:** legibility before decoration; calm confidence; generous spacing; data-first hierarchy.
- **Color philosophy:** warm paper and pale sage communicate openness; deep ink supplies authority; restrained fern green marks active states and successful progress; soft amber flags attention without alarm.
- **Layout paradigm:** compact persistent left rail paired with an airy working canvas; varied editorial panels rather than a uniform card grid.
- **Signature elements:** a distinctive ballot-mark monogram; slim fern-green status indicators; a faint paper-grain/glow accent behind key metric cards.
- **Interaction philosophy:** immediate, reversible controls with clear feedback, labelled forms, and useful empty states.
- **Animation:** subtle 160–220ms fades and short upward entrances; reduced-motion preference respected; no looping or distracting motion.
- **Typography system:** Manrope for headings and Inter for controls/data, with system sans fallbacks; compact, tabular-friendly numerical styles.
- **Brand essence:** a clearer, calmer control room for teams administering elections; trustworthy, composed, precise.
- **Brand voice:** direct, plain-language and civic-minded. Examples: “Every election, in clear view.” “A little more turnout, every hour.”
- **Wordmark & logo:** ballot-check monogram in a rounded fern tile, paired with a compact VotePanel wordmark.
- **Signature brand color:** fern `#52745B`.

## Runtime and delivery
- Existing web-db-user starter; preserve its authentication infrastructure, database connection pooling, deployment defaults, and host-managed TypeScript diagnostics.
- Managed database is shared by Preview and any published deployment; never run unsafe verification writes against it.
