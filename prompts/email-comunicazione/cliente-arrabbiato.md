---
titolo: Risposta professionale a un cliente arrabbiato
categoria: Email e comunicazione
tag: [email, reclami, de-escalation, clienti]
assistenti: [Claude, ChatGPT, Gemini]
livello: base
---

# Risposta professionale a un cliente arrabbiato

## A cosa serve
Trasforma lo sfogo di un cliente in una risposta calma che abbassa la tensione e propone una
soluzione, evitando le risposte d'impulso che rovinano il rapporto (e finiscono nelle recensioni).

## Modello consigliato
Qualunque modello recente; per casi delicati un modello più potente cura meglio il tono.

## Cosa preparare prima
- `{{MESSAGGIO_CLIENTE}}` — il messaggio/email arrivato dal cliente
- `{{COSA_E_SUCCESSO}}` — la tua versione dei fatti
- `{{SOLUZIONE}}` — cosa puoi offrire/proporre (o "da concordare")
- `{{FIRMA}}` — come ti firmi

## ▶ Prompt (copia-incolla)

```text
Sei un responsabile customer care esperto nella gestione di clienti insoddisfatti.

<contesto>
Messaggio ricevuto dal cliente: "{{MESSAGGIO_CLIENTE}}".
Cosa è successo realmente: {{COSA_E_SUCCESSO}}.
Soluzione che possiamo proporre: {{SOLUZIONE}}.
</contesto>

<obiettivo>
Scrivi una risposta via email che de-escala la situazione e propone una soluzione.
</obiettivo>

<vincoli>
- Riconosci il problema e mostra empatia nelle prime righe, prima di spiegare.
- Tono calmo e umano, mai difensivo o sarcastico. Non dare la colpa al cliente.
- Proponi la soluzione in modo concreto e indica il prossimo passo.
- Massimo 8 righe. Italiano naturale. Firma come {{FIRMA}}.
</vincoli>

<formato_output>
La sola email pronta da inviare, con oggetto suggerito in cima.
</formato_output>
```

## Esempio di output
> **Oggetto:** Ci scusiamo — risolviamo subito
> Gentile Sig.ra Bianchi, ha pienamente ragione a essere contrariata e mi dispiace per il
> disguido sull'ordine. Ho già verificato cosa è successo: il pacco è partito all'indirizzo
> sbagliato per un nostro errore. Le spedisco oggi stesso il prodotto corretto, senza alcun
> costo aggiuntivo, e le invio il codice di tracciamento entro sera. Resto a disposizione per
> qualsiasi cosa. — Luca, servizio clienti

## Varianti
- **Cliente che ha torto** — chiedi un tono comunque empatico che spieghi con gentilezza la
  situazione e offra un gesto di buona volontà senza ammettere colpe inesistenti.
- **Risposta breve** — per chat/WhatsApp: massimo 3 righe, stesso spirito.

## Note e limiti
Non promettere rimborsi o risarcimenti non indicati in `{{SOLUZIONE}}`. Per minacce legali,
gestisci con cautela e valuta un parere professionale.
