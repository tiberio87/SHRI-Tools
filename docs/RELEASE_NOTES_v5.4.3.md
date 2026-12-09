# SHRI-Tools v5.4.3

Release di manutenzione successiva alla v5.4.2.

## Correzioni

### Niente più tag `[SUBS]` nel titolo
- Per le release senza traccia audio italiana ma con sottotitoli ITA, il titolo generato non contiene più il token `[SUBS]`.
  - Prima: `The Vermilion Mask 2026 S01E09 JPN 1080p CR WEB-DL AAC 2.0 H.264 [SUBS]-ToonsHub`
  - Ora: `The Vermilion Mask 2026 S01E09 JPN 1080p CR WEB-DL AAC 2.0 H.264-ToonsHub`
- Rimossa anche la voce **Extra: SUBS** dal riquadro dei suggerimenti nome/MediaInfo.
- Il tag lingua audio (es. `JPN`) e il resto del naming restano invariati.

## Distribuzione
- Versione dell'applicazione aggiornata a **5.4.3**.
- Pubblicazione automatica della release al merge su `main`, con eseguibile Windows e pacchetti Linux x64/arm64 tramite GitHub Actions.
- Immagine Docker ricostruita automaticamente da `main`.
