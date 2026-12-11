# Team video social — settore auto

Questo repository contiene gli agenti che producono i video social dell'account business (concessionaria auto: compravendita di usato e importazione).

## Agenti (`.claude/agents/`)

| Agente | Compito |
|---|---|
| `ricercatore` | Trend, domande dei clienti, dati verificati, idee video |
| `redattore` | Piano editoriale e sceneggiature |
| `copywriter` | Didascalie, titoli, inviti all'azione, testi inserzioni |
| `produttore-video` | Video finito con HeyGen, ElevenLabs, Higgsfield |
| `media-buyer` | Campagne a pagamento, budget, test, lettura risultati |
| `email-marketing` | Newsletter e sequenze in ActiveCampaign, un argomento per mail |
| `esperto-software` | Strumenti, integrazioni, tracciamento, automazioni, guasti |

## Flusso di lavoro

1. `ricercatore` → brief con le idee migliori.
2. `redattore` → sceneggiatura. L'utente la approva.
3. `copywriter` e `produttore-video` → testi e video (possono lavorare in parallelo).
4. L'utente approva il video. Solo dopo si pubblica.
5. `media-buyer` → piano di sponsorizzazione, poi resoconto dei risultati che torna al punto 1.

`email-marketing` lavora in parallelo sulla newsletter, partendo dallo stesso brief del `ricercatore`. `esperto-software` interviene quando serve collegare, tracciare o automatizzare.

## Regole comuni

- Lingua: italiano.
- Mai inventare dati di un'auto (prezzo, chilometri, anno, garanzia) o condizioni di finanziamento: usare un segnaposto e chiedere.
- Pubblicazione, spesa pubblicitaria e generazioni costose: sempre con conferma esplicita dell'utente.
