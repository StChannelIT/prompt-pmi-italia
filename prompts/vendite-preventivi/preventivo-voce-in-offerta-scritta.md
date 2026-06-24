---
titolo: Trasformare un preventivo "a voce" in un'offerta scritta professionale
categoria: Vendite e preventivi
tag: [preventivi, offerta, vendite, b2b]
assistenti: [Claude, ChatGPT, Gemini]
livello: base
---

# Trasformare un preventivo "a voce" in un'offerta scritta professionale

## A cosa serve
Prende le quattro cose dette al telefono o di persona e le trasforma in un'offerta scritta chiara
e credibile, che mette in evidenza il valore prima del prezzo. Caso quotidiano per artigiani,
professionisti e B2B: un'offerta scritta bene chiude più vendite di un numero buttato lì.

## Modello consigliato
Qualunque modello recente. Un modello potente struttura meglio offerte complesse.

## Cosa preparare prima
- `{{AZIENDA}}` — la tua attività e cosa fai
- `{{CLIENTE}}` — nome cliente e cosa ha chiesto
- `{{LAVORO}}` — cosa comprende il lavoro/servizio (anche in punti grezzi)
- `{{PREZZO}}` — prezzo e condizioni (acconto, tempi, validità)
- `{{TONO}}` — formale o cordiale

## ▶ Prompt (copia-incolla)

```text
Sei un consulente commerciale che aiuta le PMI a scrivere offerte che fanno chiudere la vendita.

<contesto>
Mia attività: {{AZIENDA}}.
Cliente e richiesta: {{CLIENTE}}.
Cosa comprende il lavoro: {{LAVORO}}.
Prezzo e condizioni: {{PREZZO}}.
Tono desiderato: {{TONO}}.
</contesto>

<obiettivo>
Scrivi un'offerta scritta professionale pronta da inviare via email o come PDF.
</obiettivo>

<vincoli>
- Struttura: breve introduzione → il valore/risultato per il cliente → cosa è incluso (in punti)
  → prezzo e condizioni → prossimo passo chiaro.
- Metti il valore prima del prezzo. Niente tecnicismi inutili.
- Non aggiungere voci, costi o garanzie non presenti sopra.
- Tono {{TONO}}, italiano professionale.
</vincoli>

<formato_output>
L'offerta completa pronta da inviare, con oggetto email suggerito in cima.
</formato_output>
```

## Esempio di output
> **Oggetto:** La tua nuova vetrina — proposta su misura
> Gentile Sig. Rossi, grazie per il tempo di ieri. Ecco la proposta per rinnovare l'insegna del
> negozio, pensata per renderlo più visibile da via Roma...
> **Cosa è incluso:** • Progetto grafico • Realizzazione insegna 3×1 m • Installazione...
> **Investimento:** 1.450 € + IVA — acconto 30%, consegna in 3 settimane, offerta valida 15 giorni.
> **Prossimo passo:** mi confermi via email e fissiamo il sopralluogo.

## Varianti
- **Due opzioni (base/completa)** — chiedi un'offerta con due pacchetti a confronto per facilitare
  la scelta e favorire l'upsell.
- **Versione molto sintetica** — per clienti che vogliono solo l'essenziale: massimo 10 righe.

## Note e limiti
Verifica sempre prezzi e condizioni prima di inviare. Il prompt non calcola i costi: inseriscili tu.
