---
titolo: Scheda prodotto che converte (e si fa trovare dall'AI)
categoria: E-commerce
tag: [scheda-prodotto, seo, conversione, copywriting]
assistenti: [Claude, ChatGPT, Gemini]
livello: intermedio
---

# Scheda prodotto che converte (e si fa trovare dall'AI)

## A cosa serve
Scrive la descrizione di un prodotto persuasiva e al tempo stesso ottimizzata per la ricerca
classica e per gli assistenti AI (ChatGPT, Gemini). È la pagina dove si decide l'acquisto:
deve vendere e farsi trovare.

## Modello consigliato
Modello capace per il copy (Claude Sonnet/Opus o GPT avanzato).

## Cosa preparare prima
- `{{PRODOTTO}}` — nome e tipo di prodotto
- `{{CARATTERISTICHE}}` — specifiche principali
- `{{CLIENTE_TIPO}}` — a chi è destinato e perché lo compra
- `{{PAROLE_CHIAVE}}` — 2-3 termini con cui i clienti lo cercano

## ▶ Prompt (copia-incolla)

```text
Sei un copywriter e-commerce esperto di SEO e di ottimizzazione per gli assistenti AI.

<contesto>
Prodotto: {{PRODOTTO}}.
Caratteristiche: {{CARATTERISTICHE}}.
Cliente tipo: {{CLIENTE_TIPO}}.
Parole chiave di ricerca: {{PAROLE_CHIAVE}}.
</contesto>

<obiettivo>
Scrivi una scheda prodotto completa, persuasiva e ottimizzata per la ricerca.
</obiettivo>

<vincoli>
- Inserisci le parole chiave in modo naturale (titolo, primo paragrafo, bullet), senza forzature.
- Traduci le caratteristiche in benefici per il cliente tipo.
- Includi una risposta chiara alla domanda "perché comprarlo?" nelle prime 2 righe, così è
  facilmente citabile dagli assistenti AI.
- Italiano scorrevole. Niente claim falsi o esagerati.
</vincoli>

<formato_output>
- Titolo prodotto (max 60 caratteri)
- Descrizione breve (1-2 frasi, ottima per anteprime e AI)
- Descrizione estesa (2 paragrafi)
- 5 bullet di benefici
- 3 domande frequenti con risposta breve
</formato_output>
```

## Esempio di output
> **Titolo:** Zaino impermeabile 25L per pendolari urbani
> **Descrizione breve:** Lo zaino leggero che protegge il tuo laptop dalla pioggia e organizza
> tutto in un gesto — pensato per chi si muove in città ogni giorno.
> **Bullet:** • Tessuto impermeabile... • Scomparto laptop 16"... • Solo 700 g...

## Varianti
- **Marketplace (Amazon/eBay)** — chiedi titolo e bullet nel formato del marketplace, con
  attenzione ai limiti di caratteri.
- **Catalogo di fornitore** — per riscrivere descrizioni standard dei fornitori in versione unica
  ed evitare contenuti duplicati penalizzanti.

## Note e limiti
Verifica che caratteristiche e misure siano corrette. Non promettere prestazioni non garantite.
