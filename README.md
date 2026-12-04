<div align="center">

# AgroAI

**Dai dati agricoli all'intelligenza agricola.**
Piattaforma modulare per il monitoraggio del campo, l'analisi acustica, i consigli colturali,
la rotazione delle colture e la pianificazione 3D dell'azienda agricola.

[![CI](https://github.com/armnex-maan/AgroAI/actions/workflows/ci.yml/badge.svg)](https://github.com/armnex-maan/AgroAI/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-backend-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React_18-frontend-61DAFB?logo=react&logoColor=black)
![three.js](https://img.shields.io/badge/three.js-3D-000000?logo=threedotjs&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-LoRa_868-E7352C?logo=espressif&logoColor=white)
![Licenza](https://img.shields.io/badge/licenza-tutti_i_diritti_riservati-lightgrey)

[Salute delle piante](#salute-delle-piante-malattie-dalla-foto) · [Telefono](#anche-sul-telefono) · [Funzioni](#funzioni) · [Screenshot](#screenshot) ·
[Architettura](#architettura) · [Avvio rapido](#avvio-rapido) · [Stato del progetto](#stato-del-progetto) · [Documentazione](#documentazione)

<img src="docs/images/home.png" alt="Home di AgroAI: stato del campo, consiglio AI e accessi rapidi" width="900">

<sub>La Home: umidità e pH del terreno, temperatura, meteo e consiglio del giorno. In questa immagine i valori vengono dal simulatore
e sono etichettati come dati di prova.</sub>

</div>

---

## Perché AgroAI

Le decisioni in campo dipendono spesso da informazioni sparse: sensori isolati, meteo, analisi del terreno, storico
delle colture e regole regionali che non parlano tra loro. AgroAI le riunisce in un'unica piattaforma e le trasforma
in indicazioni comprensibili, **sempre con la fonte dei dati e senza presentare un consiglio come un obbligo**.

La piattaforma funziona anche **senza hardware**, grazie a un simulatore realistico: ogni dato porta l'etichetta della sua
origine (`DEMO`, `SENSORE`, previsione, inserito a mano) e i dati simulati non si mescolano mai con quelli reali.

## Salute delle piante: malattie dalla foto

Fai una foto a una foglia o a un frutto: AgroAI misura i sintomi nella foto, propone le **cause possibili in ordine di
compatibilità** e spiega cosa fare, con i rimedi naturali e la fonte. È una **valutazione visiva, non una diagnosi di
laboratorio**: ogni risultato dice cosa la foto non permette di capire e come verificarlo in campo.

<table>
<tr>
<td width="50%"><img src="docs/images/vision.png" alt="Analisi di una foglia di pomodoro"><br><sub><b>Analisi della foto</b> — coltura riconosciuta, sintomi visti, cosa la foto non dice, parti della foglia misurate</sub></td>
<td width="50%"><img src="docs/images/vision-map.png" alt="Mappa dei sintomi"><br><sub><b>Mappa dei sintomi</b> — ogni pixel classificato: verde sano, ingiallito, secco o marrone, patina biancastra</sub></td>
</tr>
<tr>
<td colspan="2"><img src="docs/images/vision-causes.png" alt="Cause possibili e cosa fare"><br><sub><b>Cause possibili e cosa fare</b> — compatibilità, indizi a favore, parere dell'IA, cura, rimedi naturali, prevenzione e come esserne sicuri, con la fonte (es. UC IPM)</sub></td>
</tr>
</table>

**Come funziona**
1. **Misura dei colori:** la foto viene divisa in tessuto sano, ingiallito (clorosi), secco o marrone (necrosi) e patina
   biancastra, in percentuale. È la parte misurata, non stimata.
2. **Modello per immagini AgroAI (v4):** DINOv2-small (Meta) estrae le caratteristiche della foto e un classificatore
   addestrato su 9 dataset pubblici (PlantDoc, PlantVillage, dataset di pomodoro, agrumi, ortaggi, frutti e pero) indica
   coltura e condizione. Nel giudizio finale conta **solo come indizio**, pesato con la sua accuratezza su foto reali.
3. **Parere dell'IA sulla foto (facoltativo):** un modello visivo (configurabile; di serie NVIDIA Nemotron VL) descrive i
   sintomi ma può scegliere solo tra le 25 cause della base di conoscenza di AgroAI: non può inventarne altre.
4. **Motore differenziale:** unisce misura, modello, parere dell'IA, risposte dell'agricoltore e dati dei sensori (per
   esempio l'umidità del terreno) e ordina le cause in *probabile / possibile / improbabile*, con gli indizi a favore e contro.

**Accuratezza del modello v4 su foto reali mai viste in addestramento**

| Prova | Foto | Causa giusta | Classe giusta tra le prime 3 |
|---|---|---|---|
| Tutte le foto di prova | 1.813 | 94,0% | 98,8% |
| Prova più difficile (PlantDoc + MultiFruit) | 375 | 87,2% | 96,0% |

I valori su serra, frutti e ortaggi sono probabilmente ottimistici (piante simili fotografate più volte). Il modello non
conosce alcune malattie del frutto (per esempio peronospora e marciume apicale): per questo il suo «sì» sui frutti conta poco.
Dettagli, dataset e limiti in [docs/plant-model.md](docs/plant-model.md).

## Anche sul telefono

L'app è pensata per essere usata in campo: sul telefono ha la barra di navigazione in basso, schede a una colonna e la
fotocamera per le foto delle piante. Le stesse funzioni della versione desktop, senza installare nulla.

<table>
<tr>
<td width="33%"><img src="docs/images/m-home.png" alt="Home sul telefono"><br><sub><b>Home</b></sub></td>
<td width="33%"><img src="docs/images/m-vision-result.png" alt="Salute delle piante sul telefono"><br><sub><b>Salute delle piante</b> — foto e risultato</sub></td>
<td width="33%"><img src="docs/images/m-vision-causes.png" alt="Cause e cura sul telefono"><br><sub><b>Cause possibili e cura</b></sub></td>
</tr>
<tr>
<td><img src="docs/images/m-planner.png" alt="Planner 3D sul telefono"><br><sub><b>Planner 3D</b></sub></td>
<td><img src="docs/images/m-advisor.png" alt="Crop Advisor sul telefono"><br><sub><b>Crop Advisor</b> — mappa satellitare</sub></td>
<td><img src="docs/images/m-sensors.png" alt="Sensori sul telefono"><br><sub><b>Analisi dei sensori</b></sub></td>
</tr>
</table>

## Funzioni

| Modulo | Cosa fa |
|---|---|
| **AgroMonitor** | Telemetria dei sensori (umidità e pH del terreno, temperatura, umidità dell'aria), avvisi, storico, flusso in tempo reale via WebSocket. Telemetria firmata HMAC da ESP32. |
| **AgroSound** | Laboratorio acustico: forma d'onda, spettrogramma, FFT/PSD. Riconoscimento con YAMNet, Google Perch 2.0 (oltre 14.000 specie) filtrato sulle specie osservate in zona (iNaturalist), BirdNET opzionale, modello addestrabile sulle registrazioni della propria azienda. Esito sempre «probabile / possibile / sconosciuto» con il modo per verificarlo. |
| **Crop Advisor** | Si tocca il campo sulla mappa satellitare: 5 anni di clima (Open-Meteo ERA5) e suolo modellato (ISRIC SoilGrids) → 19 colture in ordine di idoneità, fattore limitante, fabbisogno irriguo, consigli per risparmiare, sistemi integrati per il riso con lo stato normativo UE. |
| **Rotazione colturale** | Appezzamenti tracciati sulla mappa con area reale, divisione in parti, storico per parte, piano 2027–2030 controllato con le regole regionali (livelli: obbligatoria, disciplinare, buona pratica, suggerimento) e le loro fonti. |
| **Visual Farm Planner 3D** | L'azienda in 3D: terreno, colture con modelli botanici e fasi di crescita, serre, edifici, strade, frutteti, irrigazione. Editor per spostare e ridimensionare le parti, filari dichiarati, versioni salvate con ripristino. |
| **Generatore AI di layout** | Fino a tre proposte di suddivisione di un appezzamento, ognuna con il piano di rotazione calcolato dal motore e cifre per confrontarle. |
| **Consigli irrigui** | Fabbisogno mese per mese con Kc da FAO-56 (tabella 12) × ET0 locale meno la pioggia utile; sistema suggerito accanto a quello dichiarato; dimostrazione animata di goccia, pioggia e solchi. |
| **Salute delle piante** | Foto di foglie e frutti → misura dei sintomi, cause possibili in ordine di compatibilità (25 cause), cura, prevenzione e verifica con fonti. Modello per immagini addestrato su 9 dataset pubblici; parere dell'IA limitato alla base di conoscenza. Valutazione visiva, non una diagnosi. |
| **Rimedi naturali** | Catalogo di 36 rimedi (insetti utili, microrganismi, prodotti ammessi in biologico, pratiche) collegati ai problemi delle piante, con fonti EPPO/UE. |
| **Dispositivi** | Registrazione dei nodi ESP32, segreto per dispositivo, download di `config.h`, firmware per nodo LoRa e gateway. |
| **IA modulare** | Spiegazioni testuali opzionali con fornitori intercambiabili (Anthropic, NVIDIA, Ollama locale o nessuno). L'IA riscrive i risultati delle regole: non introduce nuove misure. |

## Screenshot

<table>
<tr>
<td width="50%"><img src="docs/images/planner-3d.png" alt="Planner 3D"><br><sub><b>Visual Farm Planner 3D</b> — colture, boschi e cielo reali, piano 2027–2030</sub></td>
<td width="50%"><img src="docs/images/planner-2d.png" alt="Planner 2D"><br><sub><b>Vista 2D</b> — parti dell'appezzamento colorate per coltura</sub></td>
</tr>
<tr>
<td><img src="docs/images/vision.png" alt="Salute delle piante"><br><sub><b>Salute delle piante</b> — analisi di una foto di pomodoro</sub></td>
<td><img src="docs/images/remedies.png" alt="Rimedi naturali"><br><sub><b>Rimedi naturali</b> — catalogo con fonti</sub></td>
</tr>
<tr>
<td><img src="docs/images/crop-advisor.png" alt="Crop Advisor"><br><sub><b>Crop Advisor</b> — scelta del campo sulla mappa satellitare</sub></td>
<td><img src="docs/images/acoustic-lab.png" alt="AgroSound"><br><sub><b>AgroSound</b> — analisi acustica con esito verificabile</sub></td>
</tr>
<tr>
<td><img src="docs/images/simulation-lab.png" alt="Modalità demo"><br><sub><b>Modalità demo</b> — scenari simulati, dati sempre etichettati</sub></td>
<td><img src="docs/images/rotation-map.png" alt="Rotazione colturale"><br><sub><b>Rotazione colturale</b> — appezzamenti, storico e piano</sub></td>
</tr>
<tr>
<td><img src="docs/images/sensors.png" alt="Analisi dei sensori"><br><sub><b>Analisi dei sensori</b> — andamento delle misure nel tempo</sub></td>
<td><img src="docs/images/devices.png" alt="Dispositivi ESP32"><br><sub><b>Dispositivi ESP32</b> — registrazione e configurazione dei nodi</sub></td>
</tr>
</table>

## Architettura

```mermaid
flowchart LR
  subgraph Campo
    N1[Nodo ESP32-S3<br/>sensori + LoRa 868]
    N2[Paletto AgroAI Stake<br/>solare + LoRa]
  end
  GW[Gateway LoRa<br/>Heltec V3]
  SIM[Simulatore<br/>scenari demo]
  subgraph Backend [Backend FastAPI]
    ING[Ingest telemetria<br/>HMAC]
    AG[Agronomia<br/>clima · suolo · rotazione · irrigazione]
    AU[Audio<br/>YAMNet · Perch · BirdNET]
    AI[IA modulare<br/>Anthropic · NVIDIA · Ollama]
    DB[(PostgreSQL + TimescaleDB<br/>SQLite in sviluppo)]
  end
  EXT[Open-Meteo ERA5<br/>ISRIC SoilGrids<br/>iNaturalist]
  UI[App web React<br/>dashboard · mappa · planner 3D]

  N1 -- LoRa --> GW
  N2 -- LoRa --> GW
  GW -- WiFi / HTTPS --> ING
  SIM --> ING
  ING --> DB
  EXT --> AG
  AG --> DB
  AU --> DB
  AI --> UI
  DB --> UI
  UI -- REST + WebSocket --> Backend
```

Dettagli in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) e [docs/API.md](docs/API.md).

## Avvio rapido

### Windows, senza Docker

Requisiti: Python 3.11+, Node.js 20+.

```powershell
# backend
cd backend
python -m venv .venv
.venv\Scripts\pip install -e ".[dev]"
copy ..\.env.example .env

# frontend
cd ..\frontend
npm install
```

Poi doppio clic su **`Avvia AgroAI.bat`** (API su http://localhost:8000, app su http://localhost:5173) e
**`Ferma AgroAI.bat`** per spegnere. In sviluppo il database è SQLite e viene creato al primo avvio.

### Con Docker

```powershell
copy .env.example .env
docker compose up --build
```

API: http://localhost:8000/docs · App: http://localhost:5173

### Test

```powershell
cd backend
.venv\Scripts\python -m pytest -q
cd ..\frontend
npx tsc --noEmit
```

## Struttura del repository

```
backend/     API FastAPI, modelli SQLAlchemy, migrazioni Alembic, motori agronomici e audio, test
frontend/    app React + Vite + TypeScript, planner 3D (three.js / react-three-fiber), asset CC0
firmware/    nodo ESP32-S3 LoRa, gateway LoRa → WiFi, sketch ESP32 di base
hardware/    progetti del nodo e del paletto AgroAI Stake (CAD, STL, render, schema)
docs/        architettura, API, roadmap, sviluppo, sicurezza, immagini
infra/       configurazione del broker MQTT
scripts/     script di avvio per lo sviluppo
.claude/     configurazione e skill di sviluppo del planner
```

## Stato del progetto

AgroAI è un progetto in sviluppo. Per onestà, ogni parte è classificata così:

| Stato | Parti |
|---|---|
| **Funziona** (software, provato con test e nel browser) | Dashboard, simulatore e modalità demo, telemetria firmata, Crop Advisor, laboratorio acustico, rotazione colturale, planner 3D con editor, salvataggio e versioni, generatore di layout, consigli irrigui |
| **Parziale** | Integrazione MQTT, previsioni meteo negli avvisi, valutazione visiva delle piante (servono foto reali per giudicarne l'accuratezza) |
| **Sperimentale** | Rilevamento di attività nel sottosuolo da suono e vibrazione: restituisce indizi, mai una specie. Non esistono prove che le vibrazioni allontanino le talpe ([hardware/agroai-stake-v1](hardware/agroai-stake-v1/README.md)) |
| **Pianificato** | Prova del firmware su schede reali, PCB, validazione in campo con agricoltori e agronomi, terreno reale (DEM) nel planner |

La [roadmap](docs/ROADMAP.md) riporta le fasi in dettaglio. Il firmware **compila** ma **non è ancora stato provato su
hardware reale**.

## Dati e fonti

| Dato | Fonte |
|---|---|
| Clima storico ed evapotraspirazione (ET0) | Open-Meteo, rianalisi ERA5 (CC BY 4.0) |
| Suolo modellato | ISRIC SoilGrids (CC BY 4.0) |
| Altezze e coefficienti colturali Kc | FAO, Irrigation and Drainage Paper 56, tabella 12 |
| Efficienze dei sistemi irrigui | FAO, Irrigation Water Management, Training Manual 4 |
| Regole di rotazione | Disciplinari regionali di produzione integrata (fonte, regione e anno per ogni regola) |
| Specie presenti in zona | iNaturalist |
| Texture, cielo e modelli 3D | Poly Haven (CC0), vedi [CREDITS](frontend/public/planner/CREDITS.md) |

Licenze delle componenti di terze parti: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Principi

- **Nessun dato inventato:** se un valore non ha una fonte, l'app scrive «non disponibile».
- **Consigli, non obblighi:** ogni indicazione dichiara il suo livello e la sua fonte.
- **Dati demo separati:** le simulazioni sono sempre etichettate e non entrano mai tra le misure reali.
- **Sicurezza:** i dissuasori acustici fisici sono disattivati di default e richiedono un'autorizzazione esplicita
  ([docs/SAFETY.md](docs/SAFETY.md)).

## Documentazione

- [Architettura](docs/ARCHITECTURE.md) · [API](docs/API.md) · [Roadmap](docs/ROADMAP.md) · [Sviluppo](docs/DEV.md)
- [Visual Farm Planner](docs/PLANNER.md) · [Sicurezza](docs/SAFETY.md) · [Modello per le piante](docs/plant-model.md)
- Firmware: [nodo LoRa](firmware/agroai_node_v1/README.md) · [gateway](firmware/agroai_lora_gateway/README.md) · [ESP32 base](firmware/esp32_agroai/README.md)
- Hardware: [AgroAI Stake v1](hardware/agroai-stake-v1/README.md) · [Nodo v1](hardware/agroai-node-v1/README.md)
- [Changelog](CHANGELOG.md) · [Segnalare un problema di sicurezza](SECURITY.md)

## Licenza

Copyright © 2026 armnex-maan. **Tutti i diritti riservati.** Il codice è pubblicato per essere consultato; non è concesso
alcun permesso di copia, modifica o distribuzione senza autorizzazione scritta. Vedi [LICENSE](LICENSE).
