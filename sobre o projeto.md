# Sobre o Projeto

## Identidade

O `awesome-healthcare-brasil` é uma biblioteca técnica open source sobre tecnologia em saúde no Brasil.

O projeto não é um sistema, produto SaaS, aplicação web ou apenas uma coleção de links. A finalidade é organizar conhecimento técnico confiável para apoiar desenvolvimento de software, integração de sistemas, compliance, segurança, interoperabilidade, faturamento hospitalar, saúde suplementar, SUS e pesquisa em saúde.

## Modelo Atual

A estrutura do projeto foi simplificada para reduzir navegação desnecessária.

O conteúdo principal fica diretamente no `README.md` da raiz, seguindo o formato de uma lista awesome com curadoria técnica.

## Estrutura

```text
awesome-healthcare-brasil/
├── README.md              a lista: apresentação, sumário, categorias, como contribuir e estado do projeto
├── LICENSE                licença MIT
└── sobre o projeto.md     identidade, missão, visão e convenções do projeto
```

## Organização do README

O `README.md` segue esta ordem:

1. Apresentação: título, frase de impacto, botões e badges.
2. Por que esta lista existe: o problema e para quem a lista serve.
3. Como ler a lista: o formato de cada item.
4. Sumário: tabela com as categorias e o que cada uma reúne.
5. Categorias, cada uma com uma frase em itálico, os itens e o link para voltar ao sumário.
6. Como contribuir, com o checklist e a prioridade de fontes.
7. Próximos passos, estado do projeto, licença e autor.

## Categorias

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

Uma nova categoria entra no README e no sumário ao mesmo tempo, e na lista acima.

## Missão

Construir a maior base de conhecimento open source sobre tecnologia em saúde no Brasil, priorizando fontes oficiais, documentação clara, padronização e facilidade de manutenção.

## Visão

Ser uma referência aberta para desenvolvedores, estudantes, pesquisadores, profissionais de TI, hospitais, clínicas, operadoras e organizações que atuam com tecnologia em saúde no Brasil.

## Convenções

- Conteúdo em português brasileiro.
- Markdown puro.
- Títulos consistentes.
- Emojis usados apenas como apoio de navegação, um por título de seção. Nos títulos ligados pelo sumário, usar emojis sem o seletor de variação (`U+FE0F`, como em ⚖️ ou 🗺️), que quebra a âncora do link no GitHub.
- Referências descritas com nome, órgão, descrição, URL e categoria, em uma linha só:

```markdown
- [Nome da referência](https://link-oficial) - Descrição objetiva do que é e para que serve. Órgão: quem publica.
```

- A mesma referência pode aparecer em mais de uma categoria, com a descrição voltada para aquele uso.
- Priorização de fontes oficiais antes de blogs, vídeos ou materiais opinativos.

## Prioridade de Fontes

1. Sites governamentais `.gov.br`.
2. DATASUS.
3. ANS.
4. ANPD.
5. ANVISA.
6. Conselhos profissionais.
7. Organizações internacionais reconhecidas, como HL7, openEHR, DICOM, ISO, WHO e UNESCO.

## Direção de Evolução

O README deve continuar sendo a porta de entrada principal. Caso o conteúdo cresça demais, a separação em arquivos só deve acontecer quando houver ganho real de manutenção e navegação.
