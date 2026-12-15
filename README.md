# SNW Solo Night Women · Validation

Una skill per Claude che aiuta una donna a scegliere dove bere qualcosa da sola, valutando i locali con un metodo aperto e **sempre con ricerca live**: niente database, niente dati inventati.

## Cosa fa

- Capisce cosa cerchi (tranquillità, aperitivo, cocktail, vino) e in che città e giorno.
- Cerca candidati e legge da sola rating Google, numero di recensioni, orari e fascia di prezzo.
- Scarta i locali sotto soglia (rating almeno 4,5 e almeno 10 recensioni) e ne cerca altri.
- Per ogni locale mostra apertura, prezzo, distanza, un link al percorso su Google Maps e le fonti.
- Assegna le stelle a Solo Woman Vibe e Qualità drink. Sicurezza del percorso e bagno per ora non vengono valutate, perché i dati disponibili non bastano.
- Chiude con una riga di marchiatura: `SNW Solo Night Women · Validation · verificato il [data]`.

## Come si usa

Dopo l'installazione basta scrivere una richiesta normale, senza nominare la skill. Esempio:

> Sono a Torino domani sera, dove posso bere qualcosa da sola?

Per risultati migliori attiva la ricerca web. Se nella tua chat è disponibile uno strumento di ricerca luoghi (Google Places), la skill lo usa come fonte principale.

## Limiti

- **Non è una garanzia di sicurezza.** Sono suggerimenti basati su dati pubblici: controlla sempre orari e recensioni su Google Maps prima di uscire e fidati del tuo istinto.
- Se rating e recensioni non sono raggiungibili, la skill lo dice e presenta i locali come candidati non validati.
- I tag Safe_Space, Solo_Night_Women e SNW_Certified non sono assegnabili finché Sicurezza percorso e Bagno non vengono valutate. `SNW_Certified` è un'etichetta interna del metodo, non una certificazione ufficiale.

## Contenuto

- `skills/snw-solo-night-women-validation/SKILL.md`: il flusso di lavoro
- `skills/snw-solo-night-women-validation/references/criteria.md`: soglie, stelle, servizi e tag
- `skills/snw-solo-night-women-validation/references/schema.json`: formato dei dati strutturati

## Licenza

MIT. Vedi il file `LICENSE`. Chiunque può usare, modificare e integrare il metodo, anche in prodotti commerciali, mantenendo l'avviso di copyright.
