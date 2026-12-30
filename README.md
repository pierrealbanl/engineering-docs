# engineering-docs

My personal technical documentation: how the web, servers and infrastructure work, explained from scratch, and the foundations of object-oriented programming in C++. The explanations are based on my own learning journey, with the goal of making the assimilation of concepts natural and gradual.

> ⚠ The documentation is written in French.

## Contents

| Category         | What it explains                                                 |
|:-----------------|:-----------------------------------------------------------------|
| C++              | Object-oriented programming, memory management, design patterns  |
| Le web           | Browsers, HTTP and HTTPS, cookies, tokens                        |
| Les serveurs     | Node.js, APIs, the path of a request and its response            |
| L’infrastructure | Load balancing, caching, databases under load, Docker, Kubernetes |

The last three categories assume no prior knowledge: a 12-year-old can read them from start to finish.

## How to Use

To clone and run this application, you'll need Git and Node.js (which comes with npm) installed on your computer.
From your command line:

```bash
# Clone this repository
$ git clone https://github.com/pierrealbanl/engineering-docs.git

# Go into the repository
$ cd engineering-docs

# Install dependencies
$ npm install

# Run the development server
$ npm run dev
```

## Front-end Standards

The code follows the conventions of [frontend-standards-skill](https://github.com/Binkce/frontend-standards-skill), installed with the other dependencies at a pinned version. [AGENTS.md](AGENTS.md) lists the documents to read and the checks to pass.

In Claude Code, `/frontend-standards-audit` audits the code against these conventions. The skill is linked in `.claude/skills/` and works once `npm install` has run.

## Create or Rename a Category

A category corresponds to a directory inside `src/app/docs`. For example, the **Les serveurs** category is created by the following directory:

```text
src/app/docs/serveurs/
```

Every Markdown file added to this directory automatically appears in that category:

```text
src/app/docs/
└── serveurs/
    ├── _category.json
    ├── preambule.md
    ├── nodejs.md
    └── api.md
```

By default, the directory name is converted into a title: hyphens become spaces and each word is capitalized. Therefore, `serveurs` becomes **Serveurs**.

To define the category label and position explicitly, create a `_category.json` file inside its directory:

```json
{
  "label": "Les serveurs",
  "position": 3
}
```

This configuration does not require any TypeScript changes. Nested categories work the same way:

```text
src/app/docs/
└── serveurs/
    ├── _category.json
    └── bases-de-donnees/
        ├── _category.json
        └── index-et-requetes.md
```

Categories and nested categories are sorted by their `position` property, then alphabetically when that property is omitted.
