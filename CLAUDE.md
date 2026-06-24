# CLAUDE.md — prompt-pmi-italia

Istruzioni per Claude Code (e per chiunque contribuisca con assistenza AI) quando lavora in
questo repository. Obiettivo del progetto: una **libreria pubblica di prompt in italiano,
pensata per le PMI**, gratuita, navigabile e di alta qualità.

**Lingua:** italiano (termini tecnici in inglese). **Pubblico:** imprenditori, artigiani,
professionisti e team di piccole e medie imprese, **senza competenze di prompt engineering**.

---

## 🎯 Principi di qualità (non negoziabili)

1. **Un task per prompt.** Niente prompt-tuttofare. Se un prompt fa due cose, sono due file.
2. **Forza la raccolta del contesto.** Il problema n.1 delle PMI è *non sapere cosa fornire*
   all'AI: ogni prompt deve avere variabili `{{ESPLICITE}}` e una sezione "Cosa preparare prima".
3. **Istruzioni in positivo.** "Scrivi in massimo 150 parole" è meglio di "non essere prolisso".
4. **Output sempre vincolato.** Specifica lunghezza, tono e formato. Mai output a forma libera.
5. **Niente fronzoli da prompt engineer.** No chain-of-thought di default, no prefilling
   (deprecato sui modelli recenti), no maiuscolo urlato ("DEVI ASSOLUTAMENTE").
6. **Provider-agnostico ma ottimizzato per Claude.** Usa tag XML (`<contesto>`, `<obiettivo>`,
   `<vincoli>`, `<formato_output>`): rendono bene su Claude e funzionano anche su ChatGPT/Gemini.

## 📐 Struttura di un prompt

Ogni prompt è **un file** in `prompts/{categoria}/{slug}.md` e segue
[`templates/_template-prompt.md`](templates/_template-prompt.md):

- **Frontmatter YAML** obbligatorio: `titolo`, `categoria`, `tag`, `assistenti`, `livello`.
- **Corpo** con le sezioni: *A cosa serve · Modello consigliato · Cosa preparare prima ·
  ▶ Prompt (copia-incolla) · Esempio di output · Varianti · Note e limiti.*
- Variabili in `{{DOPPIA_GRAFFA}}` (convenzione Anthropic), evidenti e inconfondibili.
- Il prompt copia-incolla va in un blocco ` ```text ` e usa i tag XML delle sezioni.

## 🗂️ Categorie (cartelle in `prompts/`)

`email-comunicazione` · `marketing-contenuti` · `social-media` · `customer-service` ·
`vendite-preventivi` · `ecommerce` · `operazioni` · `seo-sito`

Un prompt appartiene a **una sola** categoria (quella prevalente). Slug del file in
kebab-case, descrittivo (es. `risposta-recensione-negativa-google.md`).

## 🤖 Agenti

Gli agenti Claude Code in [`.claude/agents/`](.claude/agents/) seguono la base condivisa
[`.claude/agents/_convenzioni-agenti.md`](.claude/agents/_convenzioni-agenti.md). Quando
crei o modifichi un agente, rispetta quella base (lingua, raccolta contesto, brand-neutralità,
sicurezza sui dati).

## ✅ Checklist prima di aggiungere/modificare un prompt

- [ ] Frontmatter completo e valido.
- [ ] Una sola categoria, slug kebab-case coerente.
- [ ] Variabili `{{}}` per ogni input + sezione "Cosa preparare prima".
- [ ] Vincoli e formato di output espliciti.
- [ ] Esempio di output presente e realistico.
- [ ] Nessun dato reale di clienti negli esempi.
- [ ] Nuova voce aggiunta all'indice del [README](README.md).
- [ ] Non duplica un prompt esistente (semmai aggiungi una *Variante* a quello).

## 🚫 Cosa NON fare

- Non inserire dati personali/riservati reali negli esempi.
- Non promettere risultati ("triplica le vendite"): i prompt sono strumenti, non garanzie.
- Per categorie sensibili (legale/fiscale) aggiungi sempre un disclaimer "non è consulenza".
