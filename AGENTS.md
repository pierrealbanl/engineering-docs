# Agents

Defines where the project's conventions live and what must pass before a change is done. Read it at the start of every session.

## 1. Conventions

The conventions live in one place, the repository [frontend-standards-skill](https://github.com/Binkce/frontend-standards-skill), installed by `npm install` at the version pinned in `package.json`. Read these before writing code, in `node_modules/@binkce/frontend-standards/docs/`. Each one states when it applies.

| Document                               | Scope                                                                  |
|:---------------------------------------|:-----------------------------------------------------------------------|
| `CODE-GUIDELINES.md`                   | Formatting: whitespace, punctuation and braces, in TypeScript and CSS  |
| `NAMING-CONVENTIONS.md`                | Naming: folders, files, CSS variables, BEM classes, TypeScript symbols |
| `UX-WRITING.md`                        | Wording of every visible text                                          |
| `react/REACT-STRUCTURE-APPLICATION.md` | Where a new file belongs, in the front-end                             |
| `react/REACT-GOOD-PRACTICES.md`        | React, TypeScript, accessibility, data, security and tests             |
| `css/CSS-DESIGN-TOKENS.md`             | Design tokens, responsive design, shared styles                        |
| `COMMIT-CONVENTIONS.md`                | How a commit message is written and what belongs in one commit         |

Never edit them in `node_modules`: a convention changes in its repository, which tags a new version, and this one then installs that version.

What is proper to this repository:

* The front-end lives under `src/app/`, and the root stylesheet is `src/index.css`.
* TypeScript and CSS are formatted by Prettier (`npm run format`), not by `@stylistic/eslint-plugin`.
* The pages of the documentation are the Markdown files of `src/app/docs/`, written in French.

## 2. Skill

`/frontend-standards-audit` audits the code against these conventions. It is linked in `.claude/skills/` and comes with the same package, so it works once `npm install` has run. Never run it unless it is explicitly asked for.

## 3. Quality gates

All four must pass before a change is done:

```bash
npx tsc --noEmit -p tsconfig.app.json
npx eslint src --max-warnings=0
npm run build
npm test
```

The `-p tsconfig.app.json` is not optional. The root `tsconfig.json` is a solution file with `"files": []` and project references, so `npx tsc --noEmit` on its own type-checks nothing and passes whatever the state of the code.

`npm run build` runs `tsc -b`, which builds every referenced project and does not use the same configuration as the command above. A filename-casing error passes the first and fails the second, so run both.

Green gates are not proof the change works. Anything the user can see is verified by running the app and looking at the result.
