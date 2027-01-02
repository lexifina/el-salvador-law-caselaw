# El Salvador: case law history in git

<picture>
<source media="(prefers-color-scheme: dark)" srcset="data/effort-dark.svg">
<img alt="Court decisions of El Salvador in this repository: how many are held, by the year they were given, and how complete and correct the record is" src="data/effort-light.svg" width="880">
</picture>

The court decisions of El Salvador as a git history: one file and one commit per decision, in date order, dated by the day it was given and credited to the court that gave it.

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country’s law: this is the case law of El Salvador, which global-law reads at `el-salvador/national/caselaw/`.

**What is in it now:** 100 decisions of 14 courts or court divisions, from 3 June 1960 to 21 February 2024.

| Folder | Court | Decisions |
| --- | --- | ---: |
| [`sala-de-lo-constitucional`](sala-de-lo-constitucional) | Sala de lo Constitucional | 58 |
| [`tribunal-supremo-electoral`](tribunal-supremo-electoral) | Tribunal Supremo Electoral | 14 |
| [`sala-de-lo-contencioso-administrativo`](sala-de-lo-contencioso-administrativo) | Sala de lo Contencioso Administrativo | 6 |
| [`sala-de-lo-penal`](sala-de-lo-penal) | Sala de lo Penal | 4 |
| [`tribunal-de-sentencia`](tribunal-de-sentencia) | Tribunal de Sentencia | 3 |
| [`camara-especializada-de-lo-penal`](camara-especializada-de-lo-penal) | Camara Especializada de lo Penal | 2 |
| [`camara-segunda-de-lo-laboral`](camara-segunda-de-lo-laboral) | Camara Segunda de lo Laboral | 2 |
| [`corte-suprema-de-justicia-corte-plena`](corte-suprema-de-justicia-corte-plena) | Corte Suprema de Justicia (Corte Plena) | 2 |
| [`sala-de-lo-civil`](sala-de-lo-civil) | Sala de lo Civil | 2 |
| [`tribunal-primero-de-sentencia`](tribunal-primero-de-sentencia) | Tribunal Primero de Sentencia | 2 |
| [`tribunal-segundo-de-sentencia`](tribunal-segundo-de-sentencia) | Tribunal Segundo de Sentencia | 2 |
| [`camara-de-segunda-instancia-de-la-tercera-seccion-de-oriente`](camara-de-segunda-instancia-de-la-tercera-seccion-de-oriente) | Camara de Segunda Instancia de la Tercera Seccion de Oriente | 1 |
| [`camara-tercera-de-lo-penal-de-la-primera-seccion-del-centro`](camara-tercera-de-lo-penal-de-la-primera-seccion-del-centro) | Camara Tercera de lo Penal de la Primera Seccion del Centro | 1 |
| [`juzgado-ambiental`](juzgado-ambiental) | Juzgado Ambiental | 1 |

Each file has front matter with the court, the date, the number and the source, then the decision: `sala-de-lo-constitucional/2014/59-2014.md` is one of them.

The text is in Spanish. No translation is made.

## About this collection

Decisions (sentencias, autos, resoluciones) of the Corte Suprema de Justicia de El Salvador and its Salas (de lo Constitucional, de lo Civil, de lo Penal, de lo Contencioso Administrativo) and of other courts, as published by the Centro de Documentación Judicial (jurisprudencia.gob.sv), full text from the decision PDFs.

jurisprudencia.gob.sv refuses automated access, so the texts come from public web-archive copies of the Centro's own PDFs (Common Crawl and the Internet Archive); each file names the copy it was read from (`source_copy`). Coverage therefore follows what the archives hold, not the Centro's full database.

One file per decision, one commit per decision, dated the day of the decision. Layout: `<tribunal>/<año>/<referencia>.md` (for example `sala-de-lo-constitucional/1997/15-96-y-ac.md`), each with YAML front matter (court, date, number, url, source). Decisions on protected subjects (minors, family, sexual offences, health, asylum) are left out.

Before the courts listed below were added: 86 decisions from 1960-06-03 to 2022-09-19, 0.03% of the 300,000 documents in the Centro's jurisprudence database; 9 held back.

### Added on 2 January 2027

| Source | Court | Decisions |
| --- | --- | ---: |
| transparencia.tse.gob.sv | Tribunal Supremo Electoral | 14 |

- 4 decisions were read from scans, whole or in part, and can hold reading errors. Each commit’s `Text-source:` says so.

## Questions as git commands

| Question | Command |
| --- | --- |
| What did the court decide? | `git show main:sala-de-lo-constitucional/2014/59-2014.md` |
| The decision’s day, and the court credited with it | `git log --format="%h %(trailers:key=Decided,valueonly,separator=) %an" -- sala-de-lo-constitucional/2014/59-2014.md` |
| Every decision of 2014 | `git log --grep="^Decided: 2014" --format="%(trailers:key=Decided,valueonly,separator=) %s"` |
| Every decision that uses a phrase | `git grep -l "2014" -- sala-de-lo-constitucional/2014` |
| Everything held from one court | `git ls-files sala-de-lo-constitucional` |

**Host it yourself easily.** All it takes is git and Python, and the tools run on your machine:

```sh
git clone --depth 1 https://github.com/lexifina/global-law && cd global-law
python3 tools/countries.py add el-salvador/national/caselaw
python3 tools/law.py show 2026-12-31 el-salvador/national/caselaw/sala-de-lo-constitucional/2014/59-2014.md
```

Opened in Claude Code, Cursor, VS Code or Codex, the clone also starts a local MCP server with the same tools ([MCP.md](https://github.com/lexifina/global-law/blob/main/MCP.md)).

## Dates

Each commit is dated by the day of the decision, and carries it in its `Decided:` trailer.

- Git cannot store a date before 1970: an earlier decision’s commit is dated 1 January 1970, with the real day in the trailer and in the file.

Each decision is credited to the court that gave it. Lexifina’s own commits are marked `Kind: documentation` or `Kind: correction`.

## How it is checked

- Every commit that holds a decision names where its text came from in `Source:`.
- A correction to a text is a commit of its own, so the earlier reading stays in the history.

## What it does not show

- These are court decisions, not laws. A later decision may have overturned or departed from one held here, and that is not marked.

## Sources

The sources named under “About this collection”; each file names its own in its front matter.

## Licence

See [`LICENSE`](LICENSE). The decisions are official texts with no copyright of their own; `LICENSE` quotes the rule and the terms of each source.

Lexifina’s arrangement, commit messages, tables and tools are CC0 1.0.

## More

From [lexifina/global-law](https://github.com/lexifina/global-law):

- [FEATURES.md](https://github.com/lexifina/global-law/blob/main/FEATURES.md): every feature, and what every corpus must support (`git blame`, `law.py`, the MCP tools)
- [FAQ.md](https://github.com/lexifina/global-law/blob/main/FAQ.md): questions and answers · [CONTRIBUTING.md](https://github.com/lexifina/global-law/blob/main/CONTRIBUTING.md): proposing changes · [MCP.md](https://github.com/lexifina/global-law/blob/main/MCP.md): the MCP server · [REPRODUCE.md](https://github.com/lexifina/global-law/blob/main/REPRODUCE.md): how it was built · [CHANGELOG.md](https://github.com/lexifina/global-law/blob/main/CHANGELOG.md)
- [FRESHNESS.md](https://github.com/lexifina/global-law/blob/main/FRESHNESS.md): how current each corpus is · [Monitoring](https://github.com/lexifina/global-law/tree/main/monitoring): whether updates are running · [WATCHING.md](https://github.com/lexifina/global-law/blob/main/WATCHING.md): how each official source is watched for changes
- [performance/](https://github.com/lexifina/global-law/tree/main/performance): how fast the tools are, measured
- [visualisations/](https://github.com/lexifina/global-law/tree/main/visualisations): charts and bridges across the world's law
- [Vulnerabilities](https://github.com/lexifina/global-law/tree/main/vulnerabilities): mistakes in legislation as published
