# Componenti e dati di terze parti

AgroAI usa componenti e dati di altri autori. Restano soggetti alle loro licenze, che la licenza di AgroAI non modifica.

## Modelli di intelligenza artificiale

| Componente | Uso in AgroAI | Licenza |
|---|---|---|
| YAMNet (Google) | classificazione dei suoni, 521 classi AudioSet | Apache-2.0 |
| Perch 2.0 (Google) | riconoscimento delle specie dai suoni | Apache-2.0 |
| BirdNET | specie di uccelli, **facoltativo e disattivato di default** | CC BY-NC-SA 4.0 (solo uso non commerciale) |
| DINOv2 small (Meta) | estrazione di caratteristiche dalle foto delle piante | Apache-2.0 |

I file dei modelli non sono inclusi nel repository: vengono scaricati in `backend/media/models` (vedi `docs/plant-model.md`).

## Dataset usati per addestrare il modello delle piante

| Dataset | Licenza |
|---|---|
| PlantDoc (Singh et al. 2020) | CC BY 4.0 |
| PlantVillage (Mohanty et al. 2016) | CC BY-SA 3.0 |
| MultiFruit-6D / ABCGMP (MNIT Jaipur) | CC BY 4.0 |
| Tomato Disease (Liu 2025, Data in Brief 63:112032) | CC BY 4.0 |
| Citrus Fruits and Leaves (Rauf et al. 2019) | CC BY 4.0 |
| Comprehensive Vegetable Leaf Disease (Ikteshad et al. 2025) | CC BY 4.0 |
| Unified Tomato Ripeness (Karkooti 2026) | CC BY 4.0 |
| Fresh and Rotten Fruits (Sultana et al. 2022) | CC BY 4.0 |
| DiaMOS Plant – pero (Fenu & Malloci 2021) | CC BY 4.0 |

Le foto dei dataset non sono nel repository. Il modello addestrato deriva anche da PlantVillage (CC BY-SA 3.0): in caso di
distribuzione va citata la fonte e valutato l'obbligo di «condividi allo stesso modo».

## Dati

| Fonte | Uso | Licenza / condizioni |
|---|---|---|
| Open-Meteo (rianalisi ERA5) | clima storico, ET0, piogge | CC BY 4.0 |
| ISRIC SoilGrids | proprietà del suolo modellate | CC BY 4.0 |
| iNaturalist | specie osservate nella zona | condizioni d'uso dell'API iNaturalist |
| FAO, Irrigation and Drainage Paper 56 | altezze delle colture, coefficienti colturali Kc | pubblicazione FAO, citata come fonte |
| FAO, Irrigation Water Management – Training Manual 4 | efficienze tipiche dei sistemi irrigui | pubblicazione FAO, citata come fonte |
| Esri World Imagery | immagini satellitari della mappa | condizioni d'uso Esri (attribuzione mostrata sulla mappa) |

## Asset grafici

Texture, cielo HDRI, foglie e cespugli del planner 3D: **Poly Haven, CC0** (pubblico dominio). Elenco completo in
[frontend/public/planner/CREDITS.md](frontend/public/planner/CREDITS.md). I modelli delle colture e degli alberi da
frutto sono generati da AgroAI (`frontend/scripts/build-crop-models.mjs`).

## Librerie software principali

Backend: FastAPI, SQLAlchemy, Alembic, Pydantic, NumPy, SciPy, librosa, scikit-learn, ONNX Runtime, paho-mqtt (licenze
MIT, BSD, Apache-2.0 o EPL/EDL). Frontend: React, React Router, TanStack Query, three.js, react-three-fiber, drei,
postprocessing, MapLibre GL, Recharts, Zustand (licenze MIT, BSD-3-Clause). Firmware: Arduino core per ESP32, RadioLib
(licenze LGPL-2.1, MIT). Le licenze complete si trovano nei rispettivi pacchetti.
