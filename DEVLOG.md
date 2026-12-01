# Devlog

## 30/11 – 01/12/2026 · Setup dell'ambiente e prima esecuzione di MACI

**Obiettivo:** avere MACI v3 funzionante in locale e una baseline di riferimento.

**Fatto**
- Progetto approvato dal Prof. Ferretti via mail (MACI + policy di registrazione con credenziale verificabile).
- Creato il repo `maci-credentials`.
- Installato WSL2 con Ubuntu su Windows 10.
- Configurato Node 20 (via nvm) e pnpm 10, come richiesto da MACI v3.
- Clonato MACI v3.0.0, installate le dipendenze e fatto il build dei pacchetti principali (10/10).
- Scaricate le zkey di test.
- Eseguito il test end-to-end dei task Hardhat: **19 passing**. Il flusso completo funziona (deploy, signup, voto, merge, prove zk, tally verificato on-chain).
- Salvata la baseline del gas con FreeForAllPolicy in `NOTES.md`: `signUp` 232.101 gas, generazione prove ~52 s.

**Problemi e soluzioni**
- `wsl --install` falliva con l'errore 0x8000000d: abilitate a mano le funzionalità WSL e VirtualMachinePlatform da PowerShell come amministratore, poi riavvio.
- Ubuntu usava il Node di Windows (corepack con errore `/bin/sh^M`): disattivato il PATH di Windows in `/etc/wsl.conf`.
- Node 26 (ultima LTS) è incompatibile con MACI v3, che vuole Node 20: installato Node 20 con nvm.
- `git push` rifiutava la password: autenticazione tramite `gh auth login`.

**Scoperto**
- In MACI v3 i "gatekeeper" si chiamano **policy** (libreria Excubiae). EASPolicy e AnonAadhaarPolicy sono i modelli più vicini al caso d'uso.

**Prossimi passi**
- Giro manuale con nodo Hardhat locale e CLI, per capire ogni passaggio e preparare la demo.
- Studio del pattern policy/checker su FreeForAll, EAS e AnonAadhaar.
