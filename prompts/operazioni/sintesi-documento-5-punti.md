---
titolo: Sintetizzare un documento lungo nei 5 punti chiave
categoria: Operazioni
tag: [sintesi, documenti, produttivita, amministrazione]
assistenti: [Claude, ChatGPT, Gemini]
livello: base
---

# Sintetizzare un documento lungo nei 5 punti chiave

## A cosa serve
Estrae l'essenziale da un contratto, un report, una normativa o una lunga email, facendoti
risparmiare tempo prezioso. È il prompt più trasversale: utile a qualsiasi tipo di PMI e
professionista.

## Modello consigliato
Un modello con buona capacità di lettura di testi lunghi (Claude è particolarmente forte sui
documenti estesi). Incolla il testo o allega il file se lo strumento lo consente.

## Cosa preparare prima
- `{{DOCUMENTO}}` — il testo da sintetizzare (incollalo in fondo)
- `{{SCOPO}}` — perché lo leggi e cosa ti interessa (es. capire scadenze e costi)

## ▶ Prompt (copia-incolla)

```text
Sei un assistente esperto nella sintesi di documenti per imprenditori.

<obiettivo>
Leggi il documento e riassumilo nei punti chiave, dal punto di vista di chi deve decidere.
</obiettivo>

<contesto>
Mi serve per: {{SCOPO}}.
</contesto>

<vincoli>
- Massimo 5 punti chiave, in linguaggio semplice.
- Evidenzia separatamente eventuali scadenze, importi, obblighi o rischi.
- Se qualcosa è ambiguo o manca, segnalalo invece di inventare.
- Non aggiungere informazioni non presenti nel documento.
</vincoli>

<formato_output>
1) 5 punti chiave (elenco).
2) "Da non perdere": scadenze / importi / obblighi (se presenti).
3) "Da verificare": punti ambigui o mancanti.
</formato_output>

<documento>
{{DOCUMENTO}}
</documento>
```

## Esempio di output
> **Punti chiave:** 1) Contratto di fornitura annuale rinnovabile... 2) Pagamento a 60 giorni...
> **Da non perdere:** disdetta entro il 31/10, penale del 10% per recesso anticipato.
> **Da verificare:** non è chiaro chi copre le spese di spedizione (art. 4 ambiguo).

## Varianti
- **Verbale di riunione** — incolla gli appunti e chiedi un verbale ordinato con decisioni e
  azioni assegnate (chi fa cosa entro quando).
- **Sintesi per email** — chiedi una versione di 3 righe da inoltrare a un collega.

## Note e limiti
Per documenti legali/contrattuali la sintesi è un aiuto, non un parere: decisioni importanti
vanno verificate con un professionista. **Non incollare dati riservati in strumenti gratuiti**
non conformi alla privacy aziendale.
