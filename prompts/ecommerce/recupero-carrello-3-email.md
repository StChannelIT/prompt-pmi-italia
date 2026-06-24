---
titolo: Sequenza di 3 email per il recupero del carrello abbandonato
categoria: E-commerce
tag: [email, carrello-abbandonato, automation, conversione]
assistenti: [Claude, ChatGPT, Gemini]
livello: intermedio
---

# Sequenza di 3 email per il recupero del carrello abbandonato

## A cosa serve
Genera la sequenza di email di recupero carrello — il singolo flusso di email a più alto ritorno
per qualsiasi e-commerce. Tre messaggi a tempi diversi: promemoria, superamento dubbi, incentivo
finale.

## Modello consigliato
Modello capace per il copy (Claude Sonnet/Opus o GPT avanzato); per generare molte varianti in
serie va bene anche un modello più veloce.

## Cosa preparare prima
- `{{NOME_SHOP}}` — nome del negozio online
- `{{PRODOTTO}}` — tipo di prodotto/i lasciati nel carrello (anche generico)
- `{{TONO}}` — tono di brand (amichevole, elegante, diretto...)
- `{{INCENTIVO}}` — eventuale sconto/spedizione gratuita per la terza email (o "nessuno")
- `{{OBIEZIONI}}` — i dubbi tipici dei clienti (es. resi, tempi di consegna, taglie)

## ▶ Prompt (copia-incolla)

```text
Sei un copywriter specializzato in email marketing per e-commerce italiani.

<contesto>
Negozio online: {{NOME_SHOP}}, vende {{PRODOTTO}}.
Tono di brand: {{TONO}}.
Dubbi più comuni dei clienti: {{OBIEZIONI}}.
Incentivo disponibile per l'ultima email: {{INCENTIVO}}.
</contesto>

<obiettivo>
Scrivi una sequenza di 3 email per recuperare i carrelli abbandonati:
1. Email 1 (dopo ~1 ora): promemoria gentile, nessuna pressione.
2. Email 2 (dopo ~24 ore): superа i dubbi più comuni e ribadisci il valore.
3. Email 3 (dopo ~48-72 ore): ultima chiamata con l'incentivo (se presente) e urgenza onesta.
</obiettivo>

<vincoli>
- Ogni email: oggetto efficace + corpo di 60-120 parole + una sola call-to-action chiara.
- Tono {{TONO}}, italiano naturale. Niente urgenza falsa o aggressiva.
- Non promettere sconti diversi da quello indicato in {{INCENTIVO}}.
</vincoli>

<formato_output>
Per ciascuna delle 3 email:
- Oggetto:
- Corpo:
- Call-to-action (testo del bottone):
</formato_output>
```

## Esempio di output
> **Email 1 — Oggetto:** Hai lasciato qualcosa da noi 👀
> **Corpo:** Ciao! Abbiamo notato che hai messo qualcosa nel carrello ma non hai completato
> l'ordine. Nessun problema: te lo teniamo da parte. Vuoi dare un'altra occhiata?
> **CTA:** Torna al carrello

## Varianti
- **Senza sconto** — imposta `{{INCENTIVO}}` = "nessuno": la terza email punta su scorte limitate,
  reso facile o riprova sociale invece che sul prezzo.
- **Prodotto ad alto valore** — chiedi un tono più consulenziale e aggiungi nella seconda email
  un invito a contattare l'assistenza per consigli prima dell'acquisto.

## Note e limiti
Verifica i tempi di invio nel tuo strumento di email marketing. Rispetta il consenso marketing
(GDPR): invia solo a chi ha acconsentito.
