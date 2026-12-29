# ai-film-prompts

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude_Code-d97757)](https://docs.anthropic.com/en/docs/claude-code)
[![Higgsfield](https://img.shields.io/badge/Higgsfield-Happy_Wan-555555)](https://higgsfield.ai/cli)

**ai-film-prompts** è una raccolta di prompt che ti permette di creare con Claude Code le clip di un cortometraggio AI di 25 secondi a partire dalla tua storia. Inquadrature, tempi e proporzioni si definiscono in un'anteprima 3D senza costi, prima di spendere crediti per immagini e video.

---

## Le cinque fasi

**1. [Storia](./prompts/fase-1-storia.md)** — trasforma la tua idea in una tabella di 12 inquadrature con tempi, camera e azione.

**2. [Animatic](./prompts/fase-2-animatic.md)** — produce un'anteprima 3D a blocchi grigi con Three.js e HyperFrames.

**3. [Immagini di riferimento](./prompts/fase-3-immagini.md)** — genera le schede di personaggi e oggetti e le foto dei luoghi.

**4. [Prompt completo](./prompts/fase-4-prompt-completo.md)** — contiene il template che Claude compila per descrivere l'intero film, con un esempio completo.

**5. [Clip](./prompts/fase-5-clip.md)** — divide il film in riprese lunghe o scene brevi e le genera con l'audio.

---

## Prerequisiti

- **Claude Code** — esegue tutte le fasi, dalla tabella delle inquadrature alle clip.
- **Node.js 22.19 o successivo e FFmpeg** — richiesti da HyperFrames per produrre l'animatic.
- **Account Higgsfield con crediti** — necessario dalla fase 3 in poi per immagini e video, collegato a Claude Code tramite [CLI](https://higgsfield.ai/cli) o [MCP](https://higgsfield.ai/mcp).

---

## Installazione

1. Crea la cartella del film ed entra al suo interno:

   ```bash
   mkdir mio-film && cd mio-film
   ```

2. Installa le skill di HyperFrames, con cui Claude Code impara a costruire ed esportare il video:

   ```bash
   npx hyperframes skills update
   ```

3. Scarica la versione di Chrome che HyperFrames usa per il rendering:

   ```bash
   npx hyperframes browser ensure
   ```

4. Crea il file `package.json` del progetto:

   ```bash
   npm init -y
   ```

5. Installa Three.js, la libreria che disegna la scena 3D dell'animatic:

   ```bash
   npm install three
   ```

Verifica:

```bash
npx hyperframes doctor
```

```bash
npm list three
```

Il primo comando deve segnare con ✓ Node.js, FFmpeg e Chrome; il secondo mostra la versione di Three.js installata. Se FFmpeg non è presente, installalo con `brew install ffmpeg` su macOS o `winget install ffmpeg` su Windows.

---

## Utilizzo

1. Avvia Claude Code nella cartella del film.
2. Apri il file della fase 1, copia il prompt e sostituisci i segnaposto.
3. Prosegui con le altre fasi in ordine e nella stessa sessione, perché ogni prompt usa il risultato del precedente.

I segnaposto sono di due tipi:

- **`{{doppie graffe}}`** — da compilare prima di inviare il prompt, anche in italiano.
- **`[PARENTESI QUADRE]`** — compilate da Claude in base alla storia. Puoi scriverle tu se hai già un'idea precisa.

I prompt sono impostati su 25 secondi e 12 inquadrature. Se cambi questi valori, aggiornali in tutte le fasi.

---

Designed by **[Dario Fontanel, PhD](https://dariofontanel.com/)**

*Aiuto PMI italiane ad integrare l'intelligenza artificiale per automatizzare i lavori ripetitivi, abbattere i costi e guadagnare tempo per crescere.*

[![Sito](https://img.shields.io/badge/Sito-dariofontanel.com-4285F4?style=flat&logo=googlechrome&logoColor=white)](https://dariofontanel.com/)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=flat&logo=youtube&logoColor=white)](https://www.youtube.com/@dariofontanel)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=flat&logo=instagram&logoColor=white)](https://www.instagram.com/dariofontanel.ai/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0yMC40NDcgMjAuNDUyaC0zLjU1NHYtNS41NjljMC0xLjMyOC0uMDI3LTMuMDM3LTEuODUyLTMuMDM3LTEuODUzIDAtMi4xMzYgMS40NDUtMi4xMzYgMi45Mzl2NS42NjdIOS4zNTFWOWgzLjQxNHYxLjU2MWguMDQ2Yy40NzctLjkgMS42MzctMS44NSAzLjM3LTEuODUgMy42MDEgMCA0LjI2NyAyLjM3IDQuMjY3IDUuNDU1djYuMjg2ek01LjMzNyA3LjQzM2MtMS4xNDQgMC0yLjA2My0uOTI2LTIuMDYzLTIuMDY1IDAtMS4xMzguOTItMi4wNjMgMi4wNjMtMi4wNjMgMS4xNCAwIDIuMDY0LjkyNSAyLjA2NCAyLjA2MyAwIDEuMTM5LS45MjUgMi4wNjUtMi4wNjQgMi4wNjV6bTEuNzgyIDEzLjAxOUgzLjU1NVY5aDMuNTY0djExLjQ1MnpNMjIuMjI1IDBIMS43NzFDLjc5MiAwIDAgLjc3NCAwIDEuNzI5djIwLjU0MkMwIDIzLjIyNy43OTIgMjQgMS43NzEgMjRoMjAuNDUxQzIzLjIgMjQgMjQgMjMuMjI3IDI0IDIyLjI3MVYxLjcyOUMyNCAuNzc0IDIzLjIgMCAyMi4yMjUgMHoiLz48L3N2Zz4%3D)](https://www.linkedin.com/in/dario-fontanel/)
[![TikTok](https://img.shields.io/badge/TikTok-000000?style=flat&logo=tiktok&logoColor=white)](https://www.tiktok.com/@dario.fontanel)
[![AI Academy](https://img.shields.io/badge/AI_Academy-E7514F?style=flat&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0xMiAzIDEgOWwxMSA2IDktNC45MVYxN2gyVjlMMTIgM3pNNSAxMy4xOFYxN2MwIDEuNjYgMy4xMyAzIDcgM3M3LTEuMzQgNy0zdi0zLjgybC03IDMuODItNy0zLjgyeiIvPjwvc3ZnPg%3D%3D)](https://www.skool.com/ai-academy-2306)

Licenza [MIT](./LICENSE).
