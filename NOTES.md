# Note di lavoro

Progetto: bilancio partecipativo resistente alla coercizione con MACI v3 e una policy di registrazione basata su credenziali verificabili.
Corso: Sistemi Decentralizzati / Blockchain (Prof. S. Ferretti), LM Informatica Unibo, A.A. 2026/27.

## Ambiente

| Componente | Versione |
|---|---|
| Sistema | Windows 10 + WSL2 (Ubuntu) |
| Node.js | 20.20.2 (via nvm; MACI v3 richiede Node 20) |
| pnpm | 10.34.9 |
| MACI | v3.0.0 (tag `v3.0.0`, clonato in `~/projects/maci`) |
| zkey | artefatti di test (`pnpm download-zkeys:test`), parametri 10-1-2-2-1 |

## Log di setup

```bash
# WSL: disattivato il PATH di Windows per evitare che node/npm di Windows interferiscano con Linux
echo -e "[interop]\nappendWindowsPath=false" | sudo tee -a /etc/wsl.conf

nvm install 20 && nvm alias default 20
npm install -g pnpm@10

git clone https://github.com/privacy-scaling-explorations/maci.git
cd maci && git checkout v3.0.0
pnpm i
pnpm run build            # i build di coordinator/website non servono (Ctrl+C ok)
pnpm download-zkeys:test

cd packages/contracts
cp deploy-config-example.json deploy-config.json
pnpm run test:hardhat     # 19 passing (01/12/2026)
```

## Baseline (FreeForAllPolicy, rete hardhat in memoria, zkey di test)

Fonte: gas reporter di `pnpm run test:hardhat`, 01/12/2026.

| Operazione | Gas (media) |
|---|---|
| `MACI.signUp` | 232.101 |
| `Poll.joinPoll` | 616.244 |
| `Poll.publishMessage` | 358.725 |
| `Poll.publishMessageBatch` | 671.502 |
| `Poll.mergeState` | 173.170 |
| `MessageProcessor.processMessages` | 555.466 |
| `Tally.tallyVotes` | 434.651 |
| `Tally.addTallyResults` | 767.735 |
| `MACI.deployPoll` | 1.579.719 |
| Deploy `FreeForAllPolicyFactory` | 685.960 |

Generazione delle prove (task prove): circa 52 s su questa macchina.

Confronto chiave del progetto: gas di `MACI.signUp` con FreeForAllPolicy vs la policy custom con credenziale.

## Note su MACI v3

- I "gatekeeper" ora si chiamano **policy** (libreria Excubiae, `@excubiae/contracts`).
- `MACI.signUp` chiama `signUpPolicy.enforce(msg.sender, _signUpPolicyData)`; anche ogni poll ha una propria policy di ingresso.
- Policy di riferimento da studiare: `FreeForAllPolicy`, `EASPolicy` (basata su attestazioni), `AnonAadhaarPolicy` (prova ZK di un documento d'identità reale).

## Prossimi passi

- [ ] Giro end-to-end manuale: nodo hardhat locale + CLI (signup, joinPoll, publish, merge, prove, submit)
- [ ] Studiare il pattern policy/checker (FreeForAll, EAS, AnonAadhaar) e i relativi test
- [ ] Progettare il flusso della credenziale: issuer comunale simulato → W3C VC (firma EIP-712) → policy custom
- [ ] Implementare `ResidencyCredentialPolicy` + test
- [ ] Demo end-to-end: poll di bilancio partecipativo con 3–4 opzioni
- [ ] Misurare il gas di registrazione rispetto alla baseline, scrivere il report
