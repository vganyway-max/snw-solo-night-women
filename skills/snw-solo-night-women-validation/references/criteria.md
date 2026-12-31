# SNW Solo Night Women · Criteri di valutazione (v1.4)

Da leggere quando si assegnano ammissibilità, stelle, servizi e tag.

## Indice
1. Ammissibilità
2. Le 4 dimensioni core
3. Servizi aggiuntivi
4. Tag e certificazione
5. Validazione completa e verifica parziale

---

## 1. Ammissibilità (tutti i requisiti)

| Criterio | Soglia |
|---|---|
| Rating Google | ≥ 4.5 / 5 |
| Numero recensioni | ≥ 10 |
| Recensioni recenti | se le date sono disponibili: almeno 1 negli ultimi 6 mesi. Se non lo sono, il criterio non blocca il locale; la conferma serve solo per `SNW_Certified` |
| Fascia prezzo drink | indicativamente 7–25 € (adattare a valuta e costo della vita locale) |
| Stato operativo | aperto e attivo, non chiuso definitivamente |
| Bancone | **non è un requisito**: non deve mai essere tassativo né discriminante. Se c'è è un segnale positivo, se manca non esclude |

Se un requisito non è superato: `certification.tags = ["not_eligible"]` e motivo in `eligibility.reasonIfNotEligible`.

---

## 2. Le 4 dimensioni core (0–5 stelle; 0 = dato non verificabile)

**Stato attuale:** Sicurezza percorso e Bagno non vengono valutate perché Google non fornisce dati sufficienti: restano senza stelle finché non ci saranno dati affidabili. Per ora si valutano Solo Woman Vibe e Qualità drink.

### 🌙 Solo Woman Vibe — accoglienza per una donna sola

Le stelle non nascono dall'impressione: partono da un punto fisso e si muovono solo per segnali scritti nelle recensioni o nelle schede.

- **Punto di partenza: 3** (locale ammissibile, nessun segnale né positivo né negativo)
- **4**: almeno un segnale chiaro di accoglienza per chi è da solo o per le donne (es. "sono venuta da sola e mi sono sentita a mio agio", staff che accoglie e parla con chi è al bancone) e nessun segnale negativo
- **5**: almeno due segnali di questo tipo, da recensioni diverse, e nessun segnale negativo
- **2**: le recensioni descrivono un locale orientato a gruppi o coppie, molto rumoroso o con clientela di soli eventi, PR o influencer, con poco spazio per chi è da sola
- **1**: segnali di disagio, molestie o attenzioni indesiderate
- Il bancone, se c'è, conta solo se le recensioni lo collegano all'accoglienza di chi è da solo. Se manca, le stelle non scendono
- Se non hai potuto leggere il testo di almeno 3 recensioni, resta a 3 e dillo

### 🍸 Qualità drink

Punto di partenza = rating Google, il solo numero oggettivo:

| Rating Google | Stelle di partenza |
|---|---|
| 4,5 – 4,6 | 3 |
| 4,7 – 4,8 | 4 |
| 4,9 – 5,0 | 5 se le recensioni sono almeno 100, altrimenti 4 |

Poi si può salire o scendere **di una sola stella**, e solo con prove nel testo delle recensioni lette:
- **+1** se almeno due recensioni, diverse tra loro, lodano in modo specifico drink, vini o cocktail (non il locale in generale)
- **−1** se almeno due recensioni, diverse tra loro, criticano drink, vini o porzioni
- una recensione sola non basta per spostare le stelle
- massimo 5, minimo 1

Esempi: rating 4,5 con più recensioni che lodano la carta dei vini → 4. Rating 4,9 con 300 recensioni e una sola critica ai calici piccoli → 5.

Così due locali con un rating simile non possono avere punteggi molto diversi senza una ragione scritta.

### 🛤️ Sicurezza percorso (la zona/via, non l'interno)
- 5: zona pedonale o lungomare, ottima illuminazione, molto frequentata la sera
- 4: strada ben illuminata, traffico pedonale normale
- 3: qualche vicolo secondario ma accettabile
- 2: richiede attenzione (poca luce, poco frequentata)
- 1: sconsigliata dopo il tramonto

### 🚻 Bagno
- 5: pulito, accessibile, chiusura sicura (da recensioni/foto)
- 4: pulito con piccoli limiti
- 3: nella media
- 2: poco curato (segnalato in recensioni)
- 1: sconsigliato o assente

**Regola:** dati insufficienti per una dimensione → 0 stelle e spiegazione in `verification.notes`. Mai stimare "a occhio".

---

## 3. Servizi aggiuntivi (opzionali, mai tassativi)

Punteggio 0–5 = quanto il servizio è confermato nelle fonti. 0 = nessuna menzione trovata (non vuol dire "assente"). Si valorizzano **solo** se menzionati esplicitamente da sito, social o recensioni. Mai per analogia con altri locali.

- 🍸 **Drink custodito al bancone** quando la donna va in bagno (`reservedBarSpot`)
- 🚕 **Accompagnamento al taxi / uscita sicura** (`taxiEscort`)
- 🌙 **Referente di fiducia** in loco: nome o ruolo a cui rivolgersi (`trustedContact`)
- 🚻 **Bagno con entrata separata** (`separateBathroomEntrance`): servizio extra, mai tassativo
- 🧴 **Prodotti igienici femminili disponibili** (`feminineHygieneProducts`)

Parole chiave utili nelle recensioni: "accompagnata", "bancone", "bagno", "sicura", "gentile", "disponibile", "drink", "taxi".

---

## 4. Tag e certificazione

| Tag | Condizione |
|---|---|
| `Solo_Friendly` | ammissibile + Solo Woman Vibe ≥ 3 |
| `Safe_Space` | Sicurezza percorso ≥ 4 (non assegnabile finché Sicurezza percorso non è valutata) |
| `Solo_Night_Women` | Solo Woman Vibe = 5 **e** Sicurezza percorso ≥ 4 **e** almeno 2 servizi aggiuntivi confermati (non assegnabile finché Sicurezza percorso non è valutata) |
| `SNW_Certified` | tutte e 4 le dimensioni ≥ 4 **e** tag `Solo_Night_Women` **e** recenza confermata (almeno una recensione negli ultimi 6 mesi). Non assegnabile finché Sicurezza percorso e Bagno non sono valutate |
| `not_eligible` | non supera l'ammissibilità (esclusivo, nessun altro tag) |

Nota: `SNW_Certified` è oggi un'etichetta interna del metodo. Il marchio non è registrato e le regole d'uso del badge sono ancora da decidere: non presentarlo come certificazione ufficiale di un ente.

---

## 5. Validazione completa e verifica parziale

| Livello | Quando | Cosa produce |
|---|---|---|
| Completa (`complete`) | rating e numero di recensioni letti (da fonti o dichiarati dalla persona) | stelle, servizi, tag |
| Parziale (`partial`) | rating o recensioni non raggiungibili | candidati non validati: niente stelle, niente tag, richiesta alla persona di leggere rating e recensioni su Google Maps |

I dati dichiarati dalla persona si segnalano come tali. Se mancano ancora dati per una dimensione, quella dimensione resta a 0 stelle (non verificabile).
