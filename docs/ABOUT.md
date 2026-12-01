# About the Project

## Identity

`awesome-healthcare-brasil` is an open source technical library about healthcare technology in Brazil.

The project is not a system, a SaaS product, a web application or just a collection of links. Its purpose is to organize reliable technical knowledge that supports software development, systems integration, compliance, security, interoperability, hospital billing, supplementary health (private health plans), SUS (Brazil's public health system) and health research.

## Current Model

The project structure was simplified to avoid unnecessary navigation.

The main content lives directly in the root `README.md`, following the format of a curated awesome list.

## Structure

```text
awesome-healthcare-brasil/
├── README.md              the list: header, index, categories, how to contribute, project status and author
├── LICENSE                MIT license
├── lychee.toml            configuration for the automatic link check
├── assets/
│   └── banner.svg         animated illustration shown at the top of the README
├── docs/
│   ├── ABOUT.md           identity, mission, vision and project conventions
│   └── CONTRIBUTING.md    contribution steps, writing rules and link checking
└── .github/
    └── workflows/
        └── links.yml      link check on pushes, pull requests and once a week
```

## README Layout

The layout is based on [awesome-repos](https://github.com/pawelborkar/awesome-repos). `README.md` follows this order (section names as they appear in the README):

1. Header: a centered block with the title (starting with 🩺), an italic tagline, a row of tag-style links (index, how to contribute, about), the badges and the banner illustration (`assets/banner.svg`).
2. Índice (index): a bulleted list linking to every category, in alphabetical order.
3. The categories, as level-3 headings in alphabetical order. Each one has a table with the columns Referência, Descrição and Órgão, followed by a link back to the index.
4. Como contribuir: the row format, the submission checklist and a link to [`CONTRIBUTING.md`](./CONTRIBUTING.md).
5. Estado do projeto (project status) and Autor (author).

## Categories

Category names are listed exactly as they appear in the README, in alphabetical order:

1. Compliance e LGPD
2. Convênios e Saúde Suplementar
3. Desenvolvimento
4. Faturamento Hospitalar
5. Ferramentas
6. Financeiro
7. Glossário e Checklists
8. Inteligência Artificial
9. Interoperabilidade
10. Legislação e Regulamentação
11. Órgãos Oficiais
12. Pesquisa
13. Segurança da Informação
14. SUS

A new category is added at the same time to the README (as a section and as an entry in the Índice, both in alphabetical order) and to the list above.

## Mission

Build the largest open source knowledge base about healthcare technology in Brazil, prioritizing official sources, clear documentation, standardization and ease of maintenance.

## Vision

Be an open reference for developers, students, researchers, IT professionals, hospitals, clinics, health plan operators and organizations working with healthcare technology in Brazil.

## Conventions

- The list (`README.md`) is written in Brazilian Portuguese. Project documentation in `docs/` is written in English, with English file names.
- Plain Markdown, except for the centered README header (an HTML `<div>`), the author block and the centered closing line.
- Consistent headings, with no emojis. The only emojis in the README are the 🩺 at the start of the main title and the heart in the closing line.
- Each reference is one row in its category's table, in Portuguese, with name and URL, description and publishing body:

```markdown
| [Nome da referência](https://link-oficial) | Descrição objetiva do que é e para que serve. | Órgão que publica |
```

- The same reference may appear in more than one category, with a description focused on that use.
- Each publishing body is written the same way in every row (acronym or full name), following the rule under "Writing an item" in [`CONTRIBUTING.md`](./CONTRIBUTING.md#writing-an-item).
- Official sources come before blogs, videos or opinion pieces. Besides Brazilian public bodies and professional councils, the list accepts recognized international standards bodies and organizations (such as HL7, ISO, SNOMED International and WHO) and reference scientific libraries (such as SciELO and BVS).
- Each type of reference links to a standard source (Planalto for laws, Saúde Legis for Ministry of Health ordinances, and so on), as listed under "Where to link" in [`CONTRIBUTING.md`](./CONTRIBUTING.md#where-to-link).

## Direction

The README must remain the main entry point. If the content grows too large, it should only be split into separate files when that brings a real gain in maintenance and navigation.
