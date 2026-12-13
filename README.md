# AGENT 0.01 — sito iniziale

Questa cartella contiene il sito statico iniziale e il workflow che lo pubblica con GitHub Pages.

## File inclusi

- `index.html` — pagina iniziale del sito.
- `.github/workflows/pages.yml` — workflow GitHub Actions per pubblicare il sito su GitHub Pages.
- `README.md` — queste istruzioni.

## Caricamento da telefono

1. Estrai questo archivio ZIP sul telefono.
2. Apri il repository GitHub `agent-001`.
3. Scegli **Add file → Upload files**.
4. Carica `index.html` e `README.md`.
5. Per il workflow, crea la cartella `.github/workflows` nel repository e aggiungi al suo interno `pages.yml` (il percorso deve essere esattamente `.github/workflows/pages.yml`).
6. Premi **Commit changes**.

Nota: alcuni file manager Android nascondono le cartelle che iniziano con un punto. Per questo il file `pages.yml` è incluso anche nella cartella `workflow-da-caricare`, visibile, così puoi trovarlo facilmente. Quando lo carichi su GitHub, però, deve finire nel percorso `.github/workflows/pages.yml`.

## Attivare GitHub Pages

Nel repository vai su **Settings → Pages** e, in **Build and deployment**, seleziona **GitHub Actions**. Poi apri **Actions** e controlla che il workflow termini con il segno verde.

## Importante

Questo progetto pubblica un sito statico. Il workflow serve soltanto a distribuire i file: non genera automaticamente articoli con IA e non produce entrate. Non sono presenti link affiliati o promesse di guadagno.
