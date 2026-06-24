# 🇮🇹 prompt-pmi-italia

**La libreria di prompt in italiano pensata per le PMI.** Prompt pronti all'uso — gratuiti e
open source — per usare ChatGPT, Claude e Gemini nel lavoro di tutti i giorni: email, marketing,
social, customer service, vendite, e-commerce, amministrazione e SEO.

![Licenza CC0](https://img.shields.io/badge/licenza-CC0%201.0-green)
![PRs Welcome](https://img.shields.io/badge/PRs-benvenute-brightgreen)
![Lingua](https://img.shields.io/badge/lingua-italiano-blue)
![Prompt](https://img.shields.io/badge/prompt-11-orange)

> Solo il **15,7% delle PMI italiane** usa l'intelligenza artificiale, e il vero ostacolo non è
> il costo: è **non sapere cosa chiedere**. Questa libreria nasce per colmare esattamente quel
> vuoto, con prompt scritti bene e spiegati passo passo.

**[📂 Sfoglia i prompt](#-indice-dei-prompt)** · **[▶️ Come si usa](#️-come-si-usa-in-3-passi)** ·
**[🤖 Agenti Claude Code](#-agenti-claude-code)** · **[🤝 Contribuisci](CONTRIBUTING.md)**

---

## 👤 A chi serve

A imprenditori, artigiani, negozianti, professionisti e team di **piccole e medie imprese**
italiane che vogliono usare l'AI **senza essere esperti di prompt engineering**. Ogni prompt
è pronto da copiare, ti dice cosa preparare prima e ti mostra un esempio del risultato.

## ▶️ Come si usa (in 3 passi)

1. **Scegli** il prompt giusto nella [categoria](#-indice-dei-prompt) che ti serve.
2. **Copia** il blocco "▶ Prompt" e incollalo nel tuo assistente AI (ChatGPT, Claude, Gemini, Copilot).
3. **Sostituisci** le variabili tra `{{DOPPIA_GRAFFA}}` con i tuoi dati e invia.

Ogni prompt funziona con qualunque assistente moderno. Sono ottimizzati per Claude (usano i tag
XML) ma rendono benissimo anche su ChatGPT e Gemini.

## 📂 Indice dei prompt

### 📧 Email e comunicazione
| Prompt | A cosa serve |
|---|---|
| [Risposta a un cliente arrabbiato](prompts/email-comunicazione/cliente-arrabbiato.md) | De-escala e propone una soluzione, evitando risposte d'impulso |
| [Sollecito di pagamento (3 livelli di tono)](prompts/email-comunicazione/sollecito-pagamento-3-livelli.md) | Recupera il credito senza rovinare il rapporto |

### 📣 Marketing e contenuti
| Prompt | A cosa serve |
|---|---|
| [Da caratteristiche tecniche a benefici](prompts/marketing-contenuti/caratteristiche-in-benefici.md) | Trasforma le specifiche in motivi d'acquisto concreti |

### 📱 Social media
| Prompt | A cosa serve |
|---|---|
| [Post Instagram per attività locale](prompts/social-media/post-instagram-attivita-locale.md) | Caption pronte con hook e call-to-action, più hashtag localizzati |

### 💬 Customer service
| Prompt | A cosa serve |
|---|---|
| [Risposta a recensione negativa su Google](prompts/customer-service/risposta-recensione-negativa-google.md) | Risposta calma che converte i clienti indecisi che leggono |

### 🤝 Vendite e preventivi
| Prompt | A cosa serve |
|---|---|
| [Preventivo "a voce" → offerta scritta](prompts/vendite-preventivi/preventivo-voce-in-offerta-scritta.md) | Offerta professionale che mette il valore prima del prezzo |
| [Follow-up dopo un preventivo](prompts/vendite-preventivi/follow-up-post-preventivo.md) | Riapre la trattativa ferma senza risultare insistente |

### 🛒 E-commerce
| Prompt | A cosa serve |
|---|---|
| [Recupero carrello (3 email)](prompts/ecommerce/recupero-carrello-3-email.md) | Il flusso di email a più alto ritorno per un e-commerce |
| [Scheda prodotto che converte](prompts/ecommerce/scheda-prodotto-che-converte.md) | Descrizione persuasiva e ottimizzata anche per gli assistenti AI |

### 🗂️ Operazioni e amministrazione
| Prompt | A cosa serve |
|---|---|
| [Sintesi di un documento in 5 punti](prompts/operazioni/sintesi-documento-5-punti.md) | Estrae l'essenziale da contratti, report e normative |

### 🔍 SEO e sito web
| Prompt | A cosa serve |
|---|---|
| [Meta title e meta description](prompts/seo-sito/meta-title-description.md) | Titoli e descrizioni che migliorano i clic da Google |

> 📌 **Manca un prompt che ti servirebbe?** [Proponilo](CONTRIBUTING.md) — anche solo come idea.

## 💡 Esempio

Dal prompt *"Risposta a recensione negativa"*, fornendo la recensione e i fatti, ottieni:

> *Gentile cliente, grazie per averci scritto e ci dispiace per l'attesa di sabato. Non è il
> servizio che vogliamo offrire... Ci farebbe piacere rimediare: ci scriva a info@... — Marco, titolare*

Pronta da incollare, nel tono giusto per chi la leggerà dopo di lui.

## 🤖 Agenti Claude Code

Se usi **[Claude Code](https://claude.com/claude-code)**, il repo include degli assistenti
specializzati pronti all'uso in [`.claude/agents/`](.claude/agents/), tutti costruiti sulla
stessa [base condivisa](.claude/agents/_convenzioni-agenti.md):

- **[social-media-manager](.claude/agents/social-media-manager.md)** — contenuti e calendari social
- **[customer-care](.claude/agents/customer-care.md)** — recensioni, reclami e relazione col cliente
- **[copywriter-vendite](.claude/agents/copywriter-vendite.md)** — offerte, email commerciali, schede prodotto

Sono il passo successivo ai prompt: conversano con te, raccolgono il contesto e producono il testo finito.

## 🤝 Contribuire

I contributi sono benvenuti! Aggiungere un prompt richiede pochi minuti: leggi
[CONTRIBUTING.md](CONTRIBUTING.md) e parti dal [template](templates/_template-prompt.md).
Non sei tecnico? Apri una issue con la tua idea e la trasformiamo noi.

## 📄 Licenza

Prompt e contenuti rilasciati in **[CC0 1.0](LICENSE)** (dominio pubblico): usali come vuoi,
anche per scopi commerciali, senza attribuzione. Script e configurazioni in MIT.

## 🌐 Progetto

Curato da **[Dario Santocanale](https://saintchannel.com)** / **SaintChannel** — sviluppo AI e
strategia digitale per le imprese italiane. Trovi tutorial su Claude, prompting e AI per PMI su
**[saintchannel.com](https://saintchannel.com)**.

⭐ Se questa libreria ti è utile, lascia una stella: aiuta altre PMI a trovarla.
