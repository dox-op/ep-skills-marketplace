# Notice — agent-blast-radius

Derivata da `blast-radius` di `pstack` (https://github.com/cursor/plugins, path `pstack/skills/blast-radius/`),
MIT License, Copyright (c) 2026 Lauren Tan. Vedi `LICENSE`.

Ripresi dall'originale: l'impianto (non fidarsi del writeup, scala di certezza, "il fatto da cui dipende la
sicurezza", cosa restituire).

Aggiunte/modifiche personali:
- ambito spostato su modifiche a sistemi ad agenti (prompt, tool, routing, memoria, modello, guardrail, eval);
- elenco delle superfici dove grep si ferma specifiche per gli agenti;
- livello 5 della scala = dialogo reale sull'agente in esecuzione, confronto base/head;
- per ogni finding un dialogo utente↔agente realistico, rieseguito (N ripetizioni) e marcato `validato` o
  `ipotetico`; vedi `skills/agent-blast-radius/references/dialogo.md`;
- riepilogo JSON leggibile da macchina; testo in italiano.
