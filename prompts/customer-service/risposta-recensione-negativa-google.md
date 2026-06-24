---
titolo: Risposta a una recensione negativa su Google
categoria: Customer service
tag: [recensioni, reputazione, google, de-escalation]
assistenti: [Claude, ChatGPT, Gemini]
livello: base
---

# Risposta a una recensione negativa su Google

## A cosa serve
Trasforma una recensione negativa in una risposta pubblica calma e professionale che de-escala
il cliente e — soprattutto — rassicura tutti i potenziali clienti che la leggeranno. Una buona
risposta a una recensione negativa converte gli indecisi più di dieci recensioni positive.

## Modello consigliato
Qualunque modello recente va bene. Per situazioni delicate, un modello più potente (Claude
Sonnet/Opus, GPT più capace) gestisce meglio il tono.

## Cosa preparare prima
- `{{TESTO_RECENSIONE}}` — il testo esatto della recensione ricevuta
- `{{NOME_AZIENDA}}` — il nome dell'attività
- `{{COSA_E_SUCCESSO}}` — la tua versione dei fatti, in due righe (anche informale)
- `{{SOLUZIONE}}` — cosa offri o proponi per rimediare (se applicabile), altrimenti scrivi "nessuna"
- `{{FIRMA}}` — come ti firmi (es. "Marco, titolare")

## ▶ Prompt (copia-incolla)

```text
Sei un responsabile customer care esperto nella gestione della reputazione online di
piccole imprese italiane.

<contesto>
Attività: {{NOME_AZIENDA}}.
Recensione negativa ricevuta su Google: "{{TESTO_RECENSIONE}}".
Cosa è successo realmente: {{COSA_E_SUCCESSO}}.
Soluzione che possiamo proporre: {{SOLUZIONE}}.
</contesto>

<obiettivo>
Scrivi una risposta pubblica alla recensione.
</obiettivo>

<vincoli>
- Tono calmo, umano e professionale: la risposta la leggono soprattutto i futuri clienti.
- Ringrazia per il feedback, riconosci il disagio, senza metterti sulla difensiva.
- Se c'è una soluzione, proponila; invita a continuare in privato (email/telefono) se serve.
- Non ammettere colpe legali, non promettere rimborsi se non indicati sopra.
- Massimo 5-6 righe. Italiano naturale, non robotico.
- Firma come: {{FIRMA}}.
</vincoli>

<formato_output>
La sola risposta pronta da incollare, senza commenti aggiuntivi.
</formato_output>
```

## Esempio di output
> Gentile cliente, grazie per averci scritto e ci dispiace per l'attesa che ha vissuto sabato.
> Non è il servizio che vogliamo offrire. In quella giornata abbiamo avuto un imprevisto con il
> personale, ma è una spiegazione, non una scusa. Ci farebbe piacere rimediare: ci scriva a
> info@... e troviamo subito una soluzione. Grazie per averci dato modo di migliorare. — Marco, titolare

## Varianti
- **Recensione ingiusta o falsa** — aggiungi ai vincoli: "Mantieni toni impeccabili, esponi con
  gentilezza la nostra versione dei fatti senza accusare, lascia giudicare chi legge."
- **Recensione positiva** — usa lo stesso schema chiedendo una risposta breve e personalizzata
  che ringrazia in modo specifico (non generico) e invita a tornare.

## Note e limiti
Non incollare dati personali del cliente nella risposta pubblica. Per controversie serie
(minacce, diffamazione) valuta una consulenza legale: questo prompt non è consulenza legale.
