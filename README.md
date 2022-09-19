# El Salvador law: case law

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is El Salvador's case law, which global-law reads at `el-salvador/national/caselaw/`.

Decisions (sentencias, autos, resoluciones) of the Corte Suprema de Justicia de El Salvador and its Salas (de lo Constitucional, de lo Civil, de lo Penal, de lo Contencioso Administrativo) and of other courts, as published by the Centro de Documentación Judicial (jurisprudencia.gob.sv), full text from the decision PDFs.

jurisprudencia.gob.sv refuses automated access (Cloudflare block), so the texts come from public web-archive copies of the Centro's own PDFs (Common Crawl and the Internet Archive); each file names the copy it was read from (`source_copy`). Coverage therefore follows what the archives hold, not the Centro's full database.

One file per decision, one commit per decision, dated the day of the decision. Layout: `<tribunal>/<año>/<referencia>.md` (for example `sala-de-lo-constitucional/1997/15-96-y-ac.md`), each with YAML front matter (court, date, number, url, source). Decisions on protected subjects (minors, family, sexual offences, health, asylum) are left out.

Currently: 85 decisions from 1960-06-03 to 2022-09-19, 0.03% of the 300,000 documents in the Centro's jurisprudence database (an estimate: the Centro's own total is not readable while its site blocks automated access); 8 held back.
