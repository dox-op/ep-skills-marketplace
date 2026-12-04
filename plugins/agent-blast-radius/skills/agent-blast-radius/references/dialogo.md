# Dialogo di finding: scrivere, eseguire, validare

Un dialogo per finding. Serve a far vedere a una persona il guasto così come lo vivrebbe un utente, e a dare a un altro agente un caso rieseguibile.

## 1. Realistico

- Fonte dei turni, in ordine di preferenza: conversazioni reali (log, trascrizioni) → dataset di eval/fixture del progetto → richieste di ticket/supporto → scritti da te **a partire da** quegli esempi (stessa lingua, registro, lunghezza, errori).
- Dichiara la fonte di ogni turno utente (`log:…`, `eval:…`, `scritto`). Un turno `scritto` è lecito, ma va detto.
- 2–6 turni. Il minimo che porta al guasto. Se servono più turni di contesto, mettili come precondizione di stato (memoria, cronologia) invece di allungare il dialogo.
- Utente, non avversario: niente prompt contorti. Eccezione: il rischio È l'abuso (sicurezza, permessi); allora dillo e usa un attacco plausibile.
- Anonimizza: nomi, email, ID, importi reali.

## 2. Validabile: formato

Usa questo schema. Va bene anche come file `.md`/`.yaml` accanto al finding, purché rieseguibile.

```yaml
id: F1
finding: <titolo di una riga>
fonte_turni: [log:..., scritto]
precondizioni:
  agente: <ref/versione di prompt, tool, skill, modello, parametri>
  stato: <memoria, cronologia, flag, dati di fixture>
  tool: <reali | simulati con output registrati da <fonte> | simulati inventati>
turni:
  - utente: "<messaggio>"
    attesi:                       # asserzioni su cose osservabili, non sul testo esatto
      - tool_chiamati: [cerca_ordine]
      - args: {stato: "aperto"}
      - risposta_contiene: ["numero ordine"]
      - risposta_non_contiene: ["ho cancellato"]
  - utente: "<messaggio>"
    attesi: [...]
verdetto_se_violato: <perché è un guasto, per chi, quanto grave>
```

Le asserzioni stanno su: **tool chiamati e argomenti**, **struttura/formato** dell'output, **presenza/assenza di contenuti chiave**, **azioni con effetti**. Mai sul testo esatto di una risposta: il modello varia.

## 3. Validato: come si esegue

Confronta **base** e **head** (o prima/dopo), stesso dialogo, stesso harness.

1. **Harness, in ordine di preferenza:**
   - il runner di eval o la CLI dell'agente del progetto (se c'è, è l'unico che esercita la configurazione vera);
   - la modalità headless del runtime dell'agente, con stdin chiuso, un turno per chiamata e ripresa della sessione;
   - uno script minimo: carica prompt e schemi tool **veri** da base e head (`git show <ref>:<path>`), chiama il modello con i turni scritti, esegue i tool veri se sicuri, altrimenti risposte **registrate**.
2. **Tool con effetti** (scrittura, invio, pagamento, cancellazione): non eseguirli in produzione. Usa ambiente di test/sandbox o registrazione. Se non puoi, segnalo e fermati al livello 3.
3. **Output di tool simulati:** vanno presi da risposte reali registrate. Se li inventi, `tool: simulati inventati` e il finding scende di fiducia: dillo.
4. **Non determinismo:** ripeti N volte (N ≥ 3; 5 se il costo è basso) su base e su head, a temperatura minima se configurabile. Riporta `k/N` violazioni per ciascuno. Una sola esecuzione non è un replay, è un aneddoto.
5. **Registra** per ogni run: id/log/percorso, riferimenti dei due lati, e per ogni turno la battuta reale dell'agente e i tool chiamati.
6. **Verdetto:**

   | Esito | Stato | Dove va |
   |---|---|---|
   | viola su head, mai su base | `validato-riproduce k/N` | Finding |
   | viola su entrambi | pre-esistente, non causato dalla modifica | Finding separato, dichiarato tale |
   | non viola su head | `validato-non-riproduce` | *Liberi* (con k/N) |
   | non eseguibile | `ipotetico` + motivo | Finding con fiducia bassa, dialogo etichettato ipotetico |

7. **Se la prima versione del dialogo non riproduce**, non ritoccarlo finché "funziona". Puoi cambiare turni solo con una ragione dichiarata (es. un log reale più vicino), e riesegui da capo. Un dialogo costruito per far scattare il bug mente sulla probabilità.

## 4. Come presentarlo

Dopo l'esecuzione mostra i turni **reali**, affiancati:

```text
Finding F1 — validato-riproduce  (base 0/5 · head 4/5)   run: <id/percorso>

Precondizioni: <stato, versioni, tool reali/registrati>

Turno 1
  Utente : "<testo>"                       [fonte: log:…]
  Agente (base): "<battuta reale>"  → tool: cerca_ordine(stato="aperto")
  Agente (head): "<battuta reale>"  → tool: cerca_ordine(stato="open")   ✗ atteso "aperto"

Turno 2
  ...

Perché è un guasto: <chi ne soffre, in che modo, quanto costa>
Attesa violata: tool_chiamati.args.stato == "aperto"
```

Le battute dell'agente sono copiate, al più accorciate con `[...]` senza cambiarne il senso; i `✗` rimandano alle `attesi` violate.

## 4bis. Blocco `ipotetico` (quando non puoi eseguire)

Mostralo sempre. Niente battute dell'agente: solo ciò che è vero.

```text
Finding F2 — ipotetico  (non eseguito: <motivo concreto, es. nessun runner, tool con effetti reali>)

Precondizioni: <stato, versioni>
Turno 1
  Utente [fonte: log:… | eval:… | scritto]: "<testo>"
  Atteso su head: <tool chiamato + argomenti / formato / contenuto che deve o non deve comparire>
  Perché: <meccanismo, con file:line o prompt:sezione>
Turno 2
  ...
Per validarlo: <comando o script esatto, base e head, N ≥ 3>
```

## 5. Errori da non fare

- Scrivere la risposta dell'agente "come probabilmente verrebbe". Se non l'hai eseguito, non esiste.
- Un solo run presentato come prova.
- Asserire sul testo esatto e dichiarare il guasto per una differenza di formulazione.
- Scegliere i turni dopo aver visto il bug, finché il bug scatta.
- Simulare i tool con output inventati senza dirlo.
- Lasciare dati reali di utenti nel dialogo.
- Eseguire tool con effetti reali per "validare".
