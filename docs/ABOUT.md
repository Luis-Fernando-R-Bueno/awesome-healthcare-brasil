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
├── README.md              the list: introduction, table of contents, categories, how to contribute and project status
├── LICENSE                MIT license
├── lychee.toml            configuration for the automatic link check
├── docs/
│   ├── ABOUT.md           identity, mission, vision and project conventions
│   └── CONTRIBUTING.md    contribution steps, writing rules and link checking
└── .github/
    └── workflows/
        └── links.yml      link check on every pull request and once a week
```

## README Layout

`README.md` follows this order (section names as they appear in the README):

1. Introduction: title, tagline, buttons and badges.
2. Sumário: a table of contents listing each category and what it covers.
3. The categories, each with an italic one-line summary, its items and a link back to the table of contents.
4. Como contribuir: the item format, the submission checklist and a link to [`CONTRIBUTING.md`](./CONTRIBUTING.md).
5. Estado do projeto (project status) and Autor (author).

## Categories

Category names are listed exactly as they appear in the README:

1. Legislação e Regulamentação
2. Órgãos Oficiais
3. SUS
4. Faturamento Hospitalar
5. Convênios e Saúde Suplementar
6. Financeiro
7. Compliance e LGPD
8. Segurança da Informação
9. Interoperabilidade
10. Desenvolvimento
11. Pesquisa
12. Ferramentas
13. Inteligência Artificial
14. Glossário e Checklists

A new category is added to the README, to its table of contents and to the list above, all at the same time.

## Mission

Build the largest open source knowledge base about healthcare technology in Brazil, prioritizing official sources, clear documentation, standardization and ease of maintenance.

## Vision

Be an open reference for developers, students, researchers, IT professionals, hospitals, clinics, health plan operators and organizations working with healthcare technology in Brazil.

## Conventions

- The list (`README.md`) is written in Brazilian Portuguese. Project documentation in `docs/` is written in English, with English file names.
- Plain Markdown, except for the README introduction and table of contents, which use HTML for layout.
- The table of contents (Sumário) is an HTML table so it spans the full page width: GitHub renders Markdown tables only as wide as their content. The description column has `width="100%"` and the category cells have `nowrap`. Each new category needs a new row there.
- Consistent headings, with no emojis. The only emoji in the README is the heart in the closing line.
- Each reference is described with name, publishing body, description, URL and category, on a single line, in Portuguese:

```markdown
- [Nome da referência](https://link-oficial) - Descrição objetiva do que é e para que serve. Órgão: quem publica.
```

- The same reference may appear in more than one category, with a description focused on that use.
- Official sources come before blogs, videos or opinion pieces.

## Direction

The README must remain the main entry point. If the content grows too large, it should only be split into separate files when that brings a real gain in maintenance and navigation.
