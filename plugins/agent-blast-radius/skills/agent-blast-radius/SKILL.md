---
name: agent-blast-radius
description: "Find what a change to an agent system (system prompt, tools/schemas, skills, routing/handoff, memory, model, guardrails, evals) breaks elsewhere, beyond the diff, and attach to EVERY finding a realistic user↔agent dialogue, replayed on base and head whenever it can be run. A finding without a dialogue block is incomplete output. Use for 'blast radius of X', 'what could this break in the agent', or reviewing a small agent diff you don't trust. GUARDRAILS: (1) Every example attached to a finding is an argument, not an illustration: the finding stands or falls on it, so it must be evidence. (2) Examples must be built from real material (real conversation logs, eval datasets, fixtures, tickets, recorded tool outputs) and every agent line must be copied from a real run with a run reference; never invented, paraphrased, polished or written 'as the agent would probably answer'. (3) Never pick or tweak turns until the bug fires; an example reverse-engineered to trigger the finding misstates its probability. (4) A dialogue that was not replayed is labeled 'hypothetical' and never counts as proof. (5) If the replay does not reproduce the problem, the finding is dropped to 'Cleared', not rescued with a better-sounding example. (6) Never omit the dialogue because a replay is impossible: show it as 'hypothetical' (real-material user turns, expected observable behavior per turn, and the exact replay command), without writing any agent reply. Try the cheapest replay first. (7) Declare the source of every user turn and whether tool outputs were real, recorded or simulated."
---

# Agent blast radius

Trova cosa una modifica a un agente rompe **altrove**, prima che vada in produzione. Per ogni finding consegna un **dialogo utente↔agente** realistico che lo mostra, **rieseguito davvero** (non scritto a mano).

Elencare chi usa il file modificato non è il lavoro: lo fa grep in un secondo. Il lavoro è il guasto che grep non vede, e in un agente la maggior parte dei guasti passa per il linguaggio e per il tempo (turni, stato, contesto), non per i simboli.

Derivata da `/pstack:blast-radius` (vedi `NOTICE.md` del plugin).

## Regola madre: un finding senza replay è un'ipotesi

Un writeup che suona giusto non vale nulla: è convincente sia vero sia falso. E un dialogo inventato è peggio: sembra una prova. Quindi:

- Ogni battuta dell'**agente** in un dialogo marcato `validato` è copiata da un'esecuzione reale, con riferimento al run (id, log, file). Mai riscritta, mai "ripulita" nel contenuto.
- Se non riesci a eseguire, il dialogo è `ipotetico` e lo dichiari in testa. Non si presenta mai come evidenza.
- Non inventare caller, tool, campi o battute di un utente "tipo".

### Mai un finding senza dialogo

Ogni finding ha un blocco dialogo. **Omettere il dialogo è l'errore peggiore**: la regola "non inventare" non significa "non mostrare nulla", significa "non fingere di aver eseguito". Scala di degradazione, dall'alto:

1. **Eseguito** (`validato`): replay reale su base e head, turni utente + battute reali dell'agente.
2. **Eseguito in parte**: replay possibile solo su head, o con tool registrati/simulati; dichiaralo.
3. **Ipotetico**: non puoi eseguire. Mostra comunque il blocco con: turni **utente** (da materiale reale: log, eval, fixture, ticket, esempi nel repo; se li scrivi tu, `scritto`), per ogni turno il **comportamento osservabile atteso** sulla versione modificata e il meccanismo, e il **comando o script esatto** per rieseguirlo. **Nessuna battuta dell'agente scritta come se fosse accaduta.**
4. Se non hai neppure materiale reale su cui basarti, scrivi i turni utente come `scritto`, dillo, e abbassa la fiducia del finding.

Prima di scendere al punto 3, **prova davvero** il replay più economico: eval runner o CLI del progetto, modalità headless del runtime, script minimo con prompt e schemi presi da `git show <ref>:<path>`. Scendere senza aver provato è un errore.

## Scala di certezza (per ogni fatto da cui dipende la sicurezza)

1. Lo dici tu. Nulla.
2. Punti alla riga: `file:line` reale, o sorgente della libreria/runtime.
3. Mostri che il caso cattivo non può accadere, passo passo.
4. Eseguito: uno script/test chiama il codice o il prompt reale e fallisce forte se sbagli (es. validazione dello schema del tool, parser dell'output).
5. **Riprodotto con un dialogo reale sull'agente in esecuzione**, confronto base vs head.

Per un finding che riguarda il comportamento conversazionale, il livello 5 è il traguardo; fermati prima solo se è davvero costoso, e dì a quale livello ti sei fermato e perché.

## Dove grep si ferma in un agente

Superfici da controllare attivamente, non da elencare:

- **Prompt ↔ tool.** Il prompt cita un tool, un parametro, un enum o un nome che hai rinominato/rimosso/ristretto. Il modello continua a chiamare il vecchio nome.
- **Output dei tool nel turno dopo.** Cambia forma, ordine, troncamento, lingua o campo di un risultato: il ragionamento del turno successivo lo consuma in modi che nessun tipo descrive.
- **Conflitto tra istruzioni.** La regola nuova contraddice una vecchia (priorità, eccezioni, "sempre/mai"). Vince quella che il modello pesa di più, non quella scritta dopo.
- **Routing e trigger.** La `description` di una skill/agente/handoff ora si sovrappone a un'altra, o smette di scattare per frasi che prima scattavano.
- **Handoff e sub-agent.** Contratto di cosa passa al sub-agent e di cosa torna: formato, campi, ruolo; il chiamante parsa testo libero?
- **Stato e memoria tra turni e sessioni.** Dati scritti dalla versione vecchia (memoria, conversazioni in corso, cache) letti dalla nuova; sessioni a metà al momento del deploy.
- **Contesto e costi.** Prompt più lungo: sposta fuori il resto, invalida la prompt cache, supera il budget in conversazioni lunghe. Verifica con un conteggio token reale, non a occhio.
- **Cambio di modello/versione/parametri.** Stesse istruzioni, comportamento diverso: rifiuti, formato, uso dei tool, lingua.
- **Consumatori dell'output dell'agente.** Parser, UI, webhook, altro agente che leggono marker, JSON, frasi fisse.
- **Confini di sicurezza e permessi.** Un tool più largo, un guardrail rimosso o spostato nel prompt, una conferma che non scatta più.
- **Lingua, tono, persona.** Cosa succede con utenti che scrivono in un'altra lingua, con errori, con messaggi lunghi o in più parti.
- **Eval e fixture.** Il test passa perché misura il vecchio comportamento o perché la fixture non copre il caso.
- **Flag, ambienti, versioni pinnate, patch locali** del runtime o della libreria che interpreta prompt e tool.
- **Tempo.** Timeout, retry, tool lenti, turni concorrenti, ripresa dopo interruzione.

Non tutte contano: scegli quelle che il diff tocca davvero.

## Passi

1. **Leggi la modifica.** Diff, simboli/prompt/schemi aggiunti, cambiati, rimossi, e cosa fa ora di diverso, compresa la parte che il diff non dice. Intento dichiarato: `git log`, PR (`gh pr view`), ticket.
2. **Trova il fatto da cui dipende la sicurezza.** Spesso una modifica che sembra rischiosa è sicura per un solo fatto ("il tool nuovo è additivo e il prompt non lo nomina", "lo schema accetta ancora il vecchio valore"). Se regge, libera quasi tutto. Spendi tempo qui, non su una lista di forse.
3. **Guarda dove grep si ferma** (sezione sopra). Leggi il sorgente del runtime/libreria, versione pinnata e patch locali. Raccogli materiale reale per i dialoghi: log di conversazioni, dataset di eval, fixture, ticket, esempi nel repo. È da lì che nascono turni realistici.
4. **Sii onesto sul rischio.** Per ognuno: probabilità reale, costo reale se accade. Tieni i confermati; i verificati-e-liberi vanno in una lista a parte. Una ricerca che non trova nulla è comunque una risposta.
5. **Per ogni finding costruisci e riesegui il dialogo** secondo `references/dialogo.md`: scrittura dei turni, harness, confronto base/head, ripetizioni, verdetto. Se il replay non riproduce, il finding passa a *Liberi*.
6. **Prova il fatto di sicurezza** con uno script o un dialogo eseguito, e incolla cosa è successo.
7. Per modifiche ampie, lancia la skill `interrogate` (se installata) o più revisori indipendenti sulla stessa domanda e unisci le risposte, ma **solo i finding replicati** entrano nell'esito.

## Cosa restituire

Scrivi in italiano, semplice, senza riempitivo; togli ogni dato privato (nomi, email, ID reali) da dialoghi e log prima che escano dal repo.

1. **Cosa fa la modifica.** Incluso ciò che non è ovvio.
2. **Il fatto che la rende sicura.** Enunciato, livello raggiunto (1–5), prova. Se non provato: `non provato`.
3. **Finding**, ordinati per gravità. Ognuno ha:
   - `id`, titolo di una riga, `file:line` (o `prompt:sezione`)
   - **come si rompe** e **chi/cosa ne soffre**
   - **probabilità** e **costo**, con la ragione
   - **stato di validazione**: `validato-riproduce k/N` · `ipotetico` (+ perché non eseguito)
   - **dialogo (obbligatorio)** nel formato di `references/dialogo.md`: precondizioni, turni utente↔agente, comportamento atteso, comportamento osservato su base e su head, riferimento al run
   - **come verificare prima del merge**: il test o lo script più economico
4. **Liberi.** Cosa hai controllato e perché va bene, compresi i dialoghi che non hanno riprodotto il problema (con k/N).
5. **Prima del merge.** Il minimo di test/replay che prende il bug vero, con gli script scritti.
6. **Riepilogo leggibile da macchina** (per altri agenti che lo consumano), in coda:

```json
{
  "change": "<ref base>..<ref head>",
  "safety_fact": {"statement": "...", "level": 4, "proven": true},
  "findings": [
    {"id": "F1", "severity": "high|medium|low", "location": "file:line",
     "validation": "reproduced|not_reproduced|hypothetical", "runs": "3/3",
     "dialogue": "path o sezione"}
  ]
}
```

**Risposta:** il writeup sopra, con il fatto di sicurezza provato o marcato `non provato`, e ogni dialogo etichettato `validato` oppure `ipotetico`. Niente dialoghi scritti a mano presentati come evidenza.
