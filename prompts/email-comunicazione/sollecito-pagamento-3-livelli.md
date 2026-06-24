---
titolo: Sollecito di pagamento per fattura scaduta (3 livelli di tono)
categoria: Email e comunicazione
tag: [email, solleciti, pagamenti, amministrazione]
assistenti: [Claude, ChatGPT, Gemini]
livello: base
---

# Sollecito di pagamento per fattura scaduta (3 livelli di tono)

## A cosa serve
Genera tre versioni del sollecito di pagamento — cortese, fermo, formale — da usare in sequenza
man mano che il ritardo si prolunga. Problema universale e delicato: serve recuperare il credito
senza rovinare il rapporto col cliente.

## Modello consigliato
Qualunque modello recente.

## Cosa preparare prima
- `{{CLIENTE}}` — nome del cliente
- `{{NUMERO_FATTURA}}` — numero e data della fattura
- `{{IMPORTO}}` — importo dovuto
- `{{SCADENZA}}` — data di scadenza superata
- `{{FIRMA}}` — come ti firmi / nome azienda

## ▶ Prompt (copia-incolla)

```text
Sei un consulente amministrativo esperto nella gestione dei crediti per piccole imprese.

<contesto>
Cliente: {{CLIENTE}}.
Fattura {{NUMERO_FATTURA}}, importo {{IMPORTO}}, scaduta il {{SCADENZA}}.
</contesto>

<obiettivo>
Scrivi 3 email di sollecito da usare in sequenza, con tono crescente:
1. Promemoria cortese (presuppone una dimenticanza).
2. Sollecito fermo ma rispettoso (il ritardo si prolunga).
3. Comunicazione formale (ultimo avviso prima di azioni successive).
</obiettivo>

<vincoli>
- Ogni email: oggetto + corpo breve e chiaro.
- Resta sempre professionale, mai offensivo, anche nella terza.
- Indica con precisione fattura, importo e come saldare; offri disponibilità a chiarire.
- Italiano professionale. Firma come {{FIRMA}}.
</vincoli>

<formato_output>
Tre blocchi etichettati "Livello 1 — cortese", "Livello 2 — fermo", "Livello 3 — formale",
ciascuno con Oggetto e Corpo.
</formato_output>
```

## Esempio di output
> **Livello 1 — cortese — Oggetto:** Promemoria fattura {{NUMERO_FATTURA}}
> Gentile cliente, le ricordiamo che la fattura n. ... di € ... risulta ancora da saldare.
> Probabilmente si tratta di una svista: trova in allegato il riepilogo. Restiamo a disposizione...

## Varianti
- **Versione WhatsApp/SMS** — per il primo promemoria, una versione di 2 righe molto cordiale.
- **Cliente abituale importante** — chiedi un tono più morbido anche al secondo livello, per
  preservare la relazione.

## Note e limiti
Questo prompt non è consulenza legale: per il recupero crediti formale (diffida, decreto
ingiuntivo) rivolgiti a un professionista. Verifica importi e dati prima di inviare.
