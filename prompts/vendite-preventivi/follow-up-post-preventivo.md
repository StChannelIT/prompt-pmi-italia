---
titolo: Sequenza di follow-up dopo un preventivo non ancora accettato
categoria: Vendite e preventivi
tag: [follow-up, vendite, preventivi, recupero]
assistenti: [Claude, ChatGPT, Gemini]
livello: base
---

# Sequenza di follow-up dopo un preventivo non ancora accettato

## A cosa serve
Riapre la conversazione con un cliente che ha ricevuto un preventivo ma non ha ancora risposto,
senza risultare insistente. Recupera vendite che altrimenti si perderebbero nel silenzio: spesso
il cliente non ha detto no, si è solo distratto.

## Modello consigliato
Qualunque modello recente.

## Cosa preparare prima
- `{{CLIENTE}}` — nome del cliente
- `{{OFFERTA}}` — cosa avevi proposto (sintesi)
- `{{TEMPO_PASSATO}}` — da quanto è stato inviato il preventivo
- `{{ELEMENTO_VALORE}}` — un beneficio o motivo nuovo per rispondere (es. disponibilità, scadenza)
- `{{FIRMA}}` — come ti firmi

## ▶ Prompt (copia-incolla)

```text
Sei un consulente commerciale che recupera trattative ferme senza essere invadente.

<contesto>
Cliente: {{CLIENTE}}.
Offerta inviata: {{OFFERTA}}, circa {{TEMPO_PASSATO}} fa, ancora senza risposta.
Motivo nuovo per riaprire il dialogo: {{ELEMENTO_VALORE}}.
</contesto>

<obiettivo>
Scrivi 2 messaggi di follow-up da inviare a distanza di qualche giorno l'uno dall'altro.
</obiettivo>

<vincoli>
- Tono cortese e utile, mai pressante o colpevolizzante.
- Ogni messaggio dà un motivo concreto per rispondere e una domanda facile a cui dire sì.
- Breve: massimo 6 righe ciascuno.
- Italiano naturale. Firma come {{FIRMA}}.
</vincoli>

<formato_output>
Due email etichettate "Follow-up 1" e "Follow-up 2", ciascuna con Oggetto e Corpo.
</formato_output>
```

## Esempio di output
> **Follow-up 1 — Oggetto:** Un pensiero sulla proposta?
> Gentile Sig. Verdi, le avevo inviato la proposta per il rifacimento del bagno la settimana
> scorsa. Volevo solo assicurarmi che le fosse arrivata e chiederle se ha domande: a volte un
> dettaglio chiarito sblocca tutto. Resto a disposizione. — Andrea

## Varianti
- **Ultimo contatto** — un terzo messaggio "chiudo la pratica?" che, con garbo, dà l'ultima
  occasione di rispondere senza forzare.
- **Versione telefonica** — una traccia di 4 punti per richiamare il cliente invece di scrivere.

## Note e limiti
Non inventare scadenze o disponibilità false per creare urgenza: deve essere vero.
