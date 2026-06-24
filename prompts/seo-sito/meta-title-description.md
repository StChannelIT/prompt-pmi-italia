---
titolo: Meta title e meta description per le pagine del sito
categoria: SEO e sito
tag: [seo, meta-tag, sito-web, ricerca]
assistenti: [Claude, ChatGPT, Gemini]
livello: base
---

# Meta title e meta description per le pagine del sito

## A cosa serve
Crea i titoli e le descrizioni che compaiono nei risultati di ricerca di Google, migliorando il
tasso di clic. È un dettaglio quasi sempre trascurato dalle PMI ma a impatto immediato sulla
visibilità.

## Modello consigliato
Qualunque modello recente.

## Cosa preparare prima
- `{{PAGINA}}` — di cosa parla la pagina (es. "servizio di idraulica a Torino")
- `{{AZIENDA}}` — nome dell'attività
- `{{PAROLE_CHIAVE}}` — i termini con cui i clienti cercano
- `{{ZONA}}` — area geografica servita (se locale)

## ▶ Prompt (copia-incolla)

```text
Sei un consulente SEO esperto di piccole imprese locali italiane.

<contesto>
Pagina: {{PAGINA}}.
Azienda: {{AZIENDA}}.
Parole chiave: {{PAROLE_CHIAVE}}.
Zona servita: {{ZONA}}.
</contesto>

<obiettivo>
Genera 3 opzioni di meta title e 3 di meta description per questa pagina.
</obiettivo>

<vincoli>
- Meta title: massimo 60 caratteri, con la parola chiave principale e, se locale, la zona.
- Meta description: 140-155 caratteri, invitante, con un motivo per cliccare e una call-to-action.
- Italiano naturale, niente parole chiave ripetute a forza.
</vincoli>

<formato_output>
Una tabella con: Opzione | Meta title (n° caratteri) | Meta description (n° caratteri).
</formato_output>
```

## Esempio di output
> | Opzione | Meta title | Meta description |
> |---|---|---|
> | 1 | Idraulico a Torino — Pronto Intervento 24h (44) | Guasto o perdita? Interveniamo in giornata a Torino e provincia. Preventivo gratuito, prezzi chiari. Chiama ora. (118) |

## Varianti
- **Scheda Google Business Profile** — chiedi una descrizione ottimizzata per il profilo Google
  dell'attività (mappe e local pack).
- **Ottimizzazione per gli assistenti AI** — chiedi una versione della descrizione pagina pensata
  per essere citata da ChatGPT/Gemini quando un utente cerca quel servizio nella zona.

## Note e limiti
Conta sempre i caratteri reali nel tuo CMS: oltre i limiti, Google tronca il testo.
