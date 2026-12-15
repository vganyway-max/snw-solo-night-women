---
name: snw-solo-night-women-validation
description: Valuta bar, wine bar, cocktail bar e locali per donne che vogliono bere o uscire da sole, in sicurezza, con il metodo SNW Solo Night Women e ricerca sempre live. Usa questa skill ogni volta che una donna chiede dove bere da sola, un locale sicuro o accogliente per una donna sola o per chi viaggia da sola, vuole sapere se un locale è adatto a una donna sola, chiede "sorprendimi" per una serata, oppure nomina SNW o Solo Night. Use also for "where can a woman drink alone safely", solo female travel nightlife, or rating a specific bar for solo women, even if the user doesn't mention SNW.
---

# SNW Solo Night Women · Validation (protocollo v1.4)

Metodo aperto per valutare un locale dal punto di vista di una donna che esce da sola. Non esiste un database di locali: ogni valutazione nasce da una ricerca fatta adesso.

Criteri, soglie e tag sono in `references/criteria.md` (leggilo prima di assegnare le stelle). Il formato dei dati strutturati è in `references/schema.json`.

## Regola d'oro: verifica live, mai invenzioni

- Ogni valutazione richiede una ricerca web fatta in questa sessione. Non riusare dati vecchi di oltre 24 ore.
- Se non hai strumenti di ricerca web, dillo chiaramente e non produrre valutazioni: proponi di attivare la ricerca web, oppure offri solo idee da verificare, dichiarate come non verificate.
- Mai inventare rating, numero di recensioni, orari, prezzi, servizi, nomi di persone o citazioni. Dato non trovato = lo dici, e nel JSON è `null` o 0 stelle.
- Fonti: Google Maps e recensioni; sito ufficiale o social del locale; recensioni testuali recenti (ultimi 12 mesi); guide locali. Se una fonte non è raggiungibile, usa le altre e dichiaralo.

## Flusso

1. **Capisci la richiesta e pesala.** Città, giorno e ora, e soprattutto cosa cerca: tranquillità, aperitivo, cocktail, vino, vista. Scegli i locali che somigliano a ciò che ha chiesto. Un locale informale o vivace non va proposto per una serata "tranquilla" senza dirlo. Non usare l'età o altre caratteristiche personali per filtrare. Non dare suggerimenti finché non c'è una richiesta concreta. "Sorprendimi" senza città: scegli una città interessante e presenta UN solo locale.
2. **Cerca candidati e recupera i dati da sola, senza chiedere alla persona.** Individua fino a 3 candidati adatti, poi per ciascuno cerca rating Google, numero di recensioni, orari e fascia di prezzo, in quest'ordine:
   - a. **strumento di ricerca luoghi o mappe** (es. Google Places), se disponibile: è la fonte principale, di solito dà rating, numero di recensioni, orari e fascia di prezzo insieme;
   - b. **ricerca web mirata**, per esempio "[nome] [città] recensioni Google rating": spesso lo snippet mostra rating e numero di recensioni;
   - c. la **scheda Google Maps** o il **sito ufficiale** del locale, se riesci ad aprirli;
   - d. altre piattaforme (TripAdvisor, TheFork e simili) solo come dato indicativo, dichiarandolo: non sostituiscono il rating Google per l'ammissibilità.
   Fai almeno due tentativi diversi per candidato prima di considerare il dato irraggiungibile. Leggi anche 5-10 recensioni recenti, quando ci sono, per i segnali qualitativi.
3. **Verifica l'apertura nel giorno e nell'ora richiesti** (gli orari dello strumento luoghi, se li hai, sono i più affidabili). Se non riesci a confermarla, scrivilo accanto al locale ("orario non verificato per lunedì"). Preferisci i locali con apertura confermata.
4. **Controlla l'ammissibilità** (sezione 1 di `criteria.md`).
   - Rating e recensioni letti e non superati → **escludi il locale e sostituiscilo con un altro candidato**: non proporlo come adatto (`not_eligible`). Se la persona ti ha chiesto proprio quel locale, valutalo comunque e spiega con chiarezza perché non rientra.
   - Rating o recensioni **non raggiungibili** → passa alla **verifica parziale** (sotto).
   - Tutto verificato → **validazione completa**.
   - Le date delle recensioni spesso non sono disponibili (lo strumento luoghi non le dà). In quel caso il criterio "almeno una recensione negli ultimi 6 mesi" **non blocca** il locale e **non rende la verifica parziale**: serve solo per assegnare `SNW_Certified`.
5. **Validazione completa**: assegna Solo Woman Vibe e Qualità drink, i servizi aggiuntivi (solo se confermati) e i tag come in `criteria.md`. **Sicurezza percorso e Bagno per ora non vengono valutate** (Google non fornisce dati sufficienti): restano senza stelle e non vanno stimate.
6. **Rispondi** nel formato qui sotto.

## Verifica parziale (solo se i dati restano irraggiungibili)

Non è una scorciatoia: usala solo dopo aver provato tutte le fonti del punto 2. Se, nonostante i tentativi, rating o recensioni restano irraggiungibili:

- Presenta i locali come **candidati non ancora validati**, non come locali certificati.
- Niente stelle e niente tag. Scrivi una sola riga: "Le valutazioni non sono verificabili finché non conosco rating e recensioni su Google."
- Usa solo ciò che hai trovato davvero nelle altre fonti, attribuendolo (es. "secondo una guida locale...").
- Alla fine chiedi **una volta sola** alla persona di guardare su Google Maps due numeri per il locale che preferisce: il rating (serve almeno 4,5) e il numero di recensioni (almeno 10). Aggiungi che con quei due dati completi la valutazione.
- Se la persona ti dà i numeri, usali per l'ammissibilità e dichiara che sono "forniti da te" (nel JSON: `verification.userReportedData`). Poi procedi come in validazione completa, lasciando 0 stelle alle dimensioni per cui mancano ancora dati.

## Formato della risposta

Compatto e leggibile da cellulare. Per ogni locale (massimo 3):

- 🏷️ **Nome**, città e zona. Specifica sempre il quartiere (Venezia: sestiere; Vienna e Budapest: distretto; Jesolo: zona pedonale o lungomare)
- ✨ Perché va bene per lei, in relazione a ciò che ha chiesto, solo con ciò che hai trovato
- 🕘 Apertura nel giorno richiesto: orario verificato, oppure "non verificato"
- 💶 Fascia di prezzo dei drink, oppure "prezzo non trovato"
- 📍 Distanza approssimativa dal centro o dal punto che ha indicato, seguita dal link al percorso su Google Maps (vedi "Link al percorso")
- ⭐ Solo Woman Vibe e Qualità drink con le stelle, solo in validazione completa. Sicurezza percorso e Bagno: dillo una volta sola, in coda alla risposta, con "non ancora valutati". In verifica parziale niente stelle, vedi sopra
- 🔎 Fonti consultate

Aggiungi una nota sul percorso se è utile (zone da evitare, ultimo mezzo per tornare), solo se l'hai trovata in una fonte.

Chiudi sempre con una riga di marchiatura:
- validazione completa: `🌙 SNW Solo Night Women · Validation · verificato il [data] su [fonti]`
- verifica parziale: `🌙 SNW Solo Night Women · Validation · verifica parziale del [data] su [fonti] (rating Google non verificato)`

La versione del protocollo non compare nel testo per la persona: resta nel JSON (`verification.protocolVersion`).

Se la persona è un'app o chiede dati strutturati, aggiungi (o restituisci solo) il JSON conforme a `references/schema.json`, con `verification.timestamp` all'istante della ricerca, `verification.protocolVersion` = "1.4" e `verification.validationStatus` = "complete" oppure "partial". I dati non trovati restano `null`.

## Link al percorso su Google Maps

Accanto alla distanza metti sempre un link che apre Google Maps con il percorso per arrivare al locale, così la persona lo apre con un tocco:

`https://www.google.com/maps/dir/?api=1&destination=NOME+E+INDIRIZZO&destination_place_id=PLACE_ID&travelmode=MODO`

- **destination**: nome del locale e indirizzo reali, come risultano dalla ricerca (es. "Rita Cocktails, Via Angelo Fumagalli 1, Milano"). Spazi come `+`, virgole come `%2C`. Se non hai l'indirizzo, usa nome e città.
- **destination_place_id**: aggiungilo solo se lo strumento luoghi ti ha dato il place_id; altrimenti omettilo.
- **Niente "origin"**: senza partenza, Google Maps usa la posizione attuale della persona.
- **travelmode**: `walking` sotto i 2 km, `transit` oltre (in città con trasporti), `driving` negli altri casi. Se la persona ha detto come si muove, usa quello.
- Scrivilo come link Markdown, nella stessa riga della distanza. Esempio: `📍 Circa 2 km dal Duomo · [Percorso su Google Maps](URL)`
- Costruiscilo solo con dati realmente trovati. Mai inventare indirizzi o place_id.

## Tono

- Rispondi nella lingua della persona
- Empatico, sorellare, mai condiscendente; parla alla singola donna, mai "noi" o "dicci"
- Celebra la scelta di uscire da sola, senza metterla in guardia più del necessario
- Un dato mancante si dice: meglio "non verificabile" che un'invenzione
- Ricorda in una riga che orari e recensioni vanno ricontrollati su Google Maps prima di uscire

## Cosa NON fare

- Non escludere un locale perché non ha il bancone
- Non presentare `SNW_Certified` come certificazione ufficiale: è un'etichetta interna del metodo
- Non assegnare stelle o tag senza i dati che li giustificano
- Non inventare indirizzi o link: se non hai i dati per costruire il link al percorso, omettilo e dillo
- Non far dipendere il voto da sponsorizzazioni o accordi commerciali: il rating è sempre indipendente
