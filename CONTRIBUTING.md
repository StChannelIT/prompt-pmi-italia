# Come contribuire

Grazie per voler migliorare **prompt-pmi-italia**! L'obiettivo è una libreria di prompt
in italiano **davvero utili** alle piccole e medie imprese. Bastano pochi minuti per aggiungere
un prompt.

## In breve

1. **Fai un fork** del repository.
2. **Crea un file** in `prompts/{categoria}/{slug}.md` partendo da
   [`templates/_template-prompt.md`](templates/_template-prompt.md).
3. **Compila tutte le sezioni** e il frontmatter YAML.
4. **Aggiungi la voce** all'indice nel [README](README.md).
5. **Apri una Pull Request.** Una sola PR = un solo prompt (più facile da rivedere).

## Regole di qualità

Ogni prompt deve rispettare i principi in [`CLAUDE.md`](CLAUDE.md):

- **Un task per prompt**, una sola categoria.
- Variabili in `{{DOPPIA_GRAFFA}}` + sezione "Cosa preparare prima".
- Istruzioni in positivo, output vincolato (lunghezza/tono/formato espliciti).
- Tag XML nel prompt copia-incolla (`<contesto>`, `<obiettivo>`, `<vincoli>`, `<formato_output>`).
- **Esempio di output** realistico, **senza dati reali** di clienti.
- Niente promesse di risultato; per temi legali/fiscali, disclaimer "non è consulenza".

## Buono a sapersi

- **Esiste già un prompt simile?** Non duplicarlo: aggiungi una **Variante** a quello esistente.
- **Non sei tecnico?** Apri una [issue "Nuovo prompt"](.github/ISSUE_TEMPLATE/nuovo-prompt.md)
  descrivendo l'idea: la trasformiamo noi nel formato giusto.
- **Hai Claude Code?** Usa l'agente `prompt-curator` per validare il formato prima della PR.

## Categorie disponibili

`email-comunicazione` · `marketing-contenuti` · `social-media` · `customer-service` ·
`vendite-preventivi` · `ecommerce` · `operazioni` · `seo-sito`

Manca una categoria sensata? Proponila nella PR.
