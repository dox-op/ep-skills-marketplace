# Notice — agent-interrogate

Derivata da `interrogate` di `pstack` (https://github.com/cursor/plugins, path `pstack/skills/interrogate/`),
MIT License, Copyright (c) 2026 Lauren Tan. Vedi `LICENSE`. Il testo di partenza è la versione già riscritta
runtime-agnostic in `plugins/pstack` di questo repo.

Ripresi dall'originale: struttura in passi (scope, intent, reviewer su modelli diversi, sintesi, giudizio del
lead), i quattro bucket (Act on / Consider / Noted / Dismissed), `Agreement Map`, principi di filtro.

Aggiunte/modifiche personali:
- ambito spostato su modifiche a sistemi ad agenti; rubric riscritta (istruzioni, contratti dei tool,
  conversazione e stato, handoff, sicurezza, modello/runtime, verifica);
- `code-quality-review.md` dell'originale non portato: la parte utile è assorbita nella rubric;
- regola delle prove: ogni finding ha un dialogo utente↔agente; i reviewer lo *propongono* (ipotesi), il lead lo
  *riesegue* su base e head (N ≥ 3) e solo allora vale come evidenza; `hypothetical` non è mai prova;
- guardrail nella `description`; nuovo `references/dialogue.md` per scrittura, replay e presentazione;
- `lead-judgment.md` esteso con evidenza prima di tutto e varianza del modello (k/N).
