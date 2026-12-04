# Visual Farm Planner 3D

Vista e editor 3D/2D/satellite dei dati di rotazione colturale (Consigli → Rotazione colturale → Planner 3D).
Il planner mostra i dati: non sceglie mai colture né verdetti, che arrivano solo dal motore di rotazione
(`backend/app/ml/agronomy/rotation*.py`).

## Regole
1. **Independent from AgroVision.** Never touch `backend/app/ml/vision/*`, the v4 plant model, diagnosis APIs.
2. **One agronomic engine.** Crop choice, verdicts, reasons come only from `backend/app/ml/agronomy/rotation*.py`
   through `/api/v1/rotation/*`. The 3D scene may display them, never recompute them.
3. **Everything drawn is data.** Each bed, crop, greenhouse, tank, path maps to a `plot_sections` row, a
   `crop_history` / `planned_crops` row, or `plot_conditions` (irrigation). No decorative objects pretending to be data;
   pure scenery (trees around the farm, sky) is allowed only if visibly not selectable.
4. **No invented numbers.** Heights: FAO-56 Table 12 (`crop_heights.py`). If a value has no source, show
   "non disponibile", never a guess. Row counts / spacings are not shown as agronomic data unless sourced.
5. **Proposals are labelled.** Unsaved plans are "Proposta di AgroAI"; saved plans are "Piano"; history is "Oggi".
6. **Real scale first.** Geometry in metres. Any visual exaggeration (plant size) is shown on screen with its factor.
7. **Demo data only in demo mode.** Never write fake plots or crops to the database from the planner.


## Farm geometry

- Plot traced on the map: `fields.polygon` = GeoJSON Polygon [[lon, lat]...] plus `origin` [lon0, lat0] (north-west
  corner) and `k` [kx, ky] metres per degree. Real area: spherical formula in `backend/app/ml/agronomy/geo.py`
  (same as Turf.js `area`).
- Local editor grid: metres, **x to the east, y to the south**, origin = north-west corner of the bounding box.
  `fields.outline` holds the plot shape in this grid; `width_m` / `length_m` are the bounding box.
- Sections (`plot_sections`): axis-aligned rectangles x, y, w, h in the same grid; real area = rectangle clipped to the
  outline (`geo.area_in`, frontend `clipToRect` in `rotation/plotGeo.ts`).
- 3D world: metres, X east, Y up, Z south. Plot local (x, y) -> world (offset.x + x, 0, offset.z + y), where the plot
  offset comes from its `origin` relative to the farm reference point (first traced plot), using that plot's `k`.
- Plots without a map boundary are placed in a row to the east, 10 m apart, and labelled "non tracciato".
- Auto split: `POST /rotation/plots/{id}/auto-layout` (equal real area strips, paths 0.6 m garden / 3 m field).

## Farm elements (phase 3)
- Table `farm_features` (alembic 0006): kind, name, GeoJSON geometry in WGS84, props. API `/api/v1/rotation/features`
  (GET list + kinds spec + FAO tree heights, POST, PUT, DELETE). Validation per kind in `rotation_features.py` (SPEC):
  building/tank/well = Point, road/pipe/hedge = LineString, orchard/vineyard/pond = Polygon. Unknown props are dropped,
  numbers out of range are refused, missing numbers stay empty (the 3D shows an indicative layout and says so).
- Farm frame conversion: `toWorld` / `toLonLat` in `planner/Structures.tsx`, reference = first traced plot (origin, k).
  No traced plot -> elements cannot be placed (the UI explains why).
- Orchard / vineyard trees: GLB in `public/planner/trees` (same LOD contract), heights from FAO-56 Table 12
  (`crop_heights.TREE_HEIGHT_M`). No sourced bloom/fruit calendar: with a month selected, fruits are hidden.

## Interactive editor (phase 4)
- Tool «Modifica forme» (move icon): handles on the selected section (yellow = move, white = resize corners/edges) or farm
  element (yellow = move, white = vertices). `planner/Editor.tsx` (SectionGizmo, FeatureGizmo): drag on the ground plane,
  snap 10 cm, clamped inside the plot bbox, camera controls paused while dragging; handle size constant on screen.
- Sections are edited as DRAFTS: `VisualPlanner` keeps `Snap { edits, layouts }` in the undo/redo stack; `farmV` = farm
  with draft sections. New parts get `tmp-…` ids; «Salva progetto» PUTs `/plots/{id}/layout` first (ids keep history), maps
  tmp ids to the returned ones, then saves plans (parts that no longer exist fall back to the whole plot).
- New parts: palette «Parti di un appezzamento» -> tap two opposite corners inside a plot (`placingRef` avoids lost taps).
- Rows declared by the farmer: `plot_sections.row_spacing_m / plant_spacing_m / row_dir` (alembic 0007, validated
  0.1-20 m / 0.05-20 m / "x"|"y"); API returns `rows` only when spacing is declared. The 3D uses the declared spacing
  when it is wider than the (exaggerated) plants; `rowsAlongY` follows `row_dir`.
- Moving crops: Props «Sposta questa coltura in…» moves or swaps crops between parts for the chosen year; both are
  re-checked by the rotation engine (`/check`).
- Farm elements move/reshape saves at once (PUT feature geometry). New kind `sprinkler` (Point; type, radius_m, flow_l_h):
  wetted circle drawn only when the radius is declared.

## AI Farm Layout Generator (phase 6)
- `backend/app/ml/agronomy/layout_generator.py` (pure geometry): `variants()` -> up to 3 layouts: «Strisce lungo il lato
  lungo», «Strisce lungo il lato corto», «Serra a nord e strisce» (only with greenhouse_m2; north side because its shadow
  falls north, northern hemisphere) + optional water point at the start of the middle path. Strips have equal REAL area
  inside the outline; strips narrower than 1 m are not offered. Parts default = wanted crops + 2 (3..8) and path width
  0.6 m garden / 3 m field: both labelled in `why` as AgroAI choices, not norms.
- `POST /rotation/plots/{id}/layout-ai` {goals?, parts?, path_m?, greenhouse_m2?, water_point}: for each variant runs
  `rotation_planner.plan_plot` (crops only from the rotation engine; new parts use the whole-plot history) and returns
  metrics (parts, growing m², path share, verdict counts, share of wanted crops placed, unplaced) and a comparison score
  (60% rules / 30% wanted placed / 10% ground not lost in paths; ties -> fewer paths), stated as not agronomic data.
  Writes NOTHING.
- Frontend `planner/AiGenerator.tsx` (lazy): options, variant cards with a top-view sketch, reasons, «Prova nel 3D» =
  pushes the layout + its plan as unsaved draft (tmp ids, proposed flag) -> undo or «Salva progetto» (phase 5 save maps ids).

## Crop models

- Procedural geometry in `planner/plants.ts`, one model per crop or crop group, built from a few low-poly parts
  (stem, leaves, fruit/head). Each part is an InstancedMesh: all plants of a bed share it.
- Group (from rotation.CROPS): frutto, foglia, radice, legume, cereale. Special models: tomato, pepper, eggplant
  (bush + fruits), zucchini/pumpkin/melon (wide leaves + fruits on ground), lettuce/cabbage (head), maize, sunflower,
  wheat/barley (dense ears), onion/garlic/leek (upright blades), carrot/radish (feathery tuft), beans/peas (climbing bush).
- Height = FAO-56 Table 12 mean maximum height (`height_m` in the crop catalog). Crops missing from the table are
  drawn at 0.3 m and the panel says the height is not available.
- Colours: crop colour from `types.ts cropColor`, natural tints for leaves (greens) and fruits (real colours).
- Assets in `frontend/public/planner` are CC0 from Poly Haven (see CREDITS.md): sky, PBR textures (soil, gravel, roof tiles,
  plaster, corrugated iron, planks) and two shrub photoscans. Photoscanned trees are too heavy (millions of triangles). Any new download needs the user's
  approval (file, source, size) and a CREDITS line. Prefer < 2 MB per file; no 50+ MB models.

## Crop library (phase 2)
- Source of truth: `frontend/scripts/crops/crops.mjs` (botanical generators) + `geometry.mjs` (blade, palmate leaf,
  tube, lathe). Build: `node scripts/build-crop-models.mjs` -> `public/planner/crops/<crop>.glb` + `planner/crops/manifest.json`.
- GLB contract: nodes `LOD0` (near, <= ~3k tris), `LOD1` (middle, <= ~650), `LOD2` (far, <= 20); optional `*_green`
  variants (cereals before ripening). Meshes named by part: leaves, stem, fruit, flower, ear, cob, silk, tassel, head, root.
  Height normalised to 1 m (scaled at runtime by FAO-56 height x stage x visual factor). An artist model in Blender with
  the same names replaces a file with no code change.
- Dedicated models: tomato, pepper, eggplant, potato, zucchini, pumpkin, cabbage, lettuce, carrot, bean, wheat, barley,
  maize; aliases: green_bean -> bean, cucumber -> zucchini. Other crops use the procedural fallback in plants.ts.
- Growth stage from the indicative calendar (`/rotation/calendar`, `stageFor` in cropLibrary.ts): young 0.35x (no
  fruit/flowers), growing 0.75x (flowers, green ears), mature 1x; "none"/"harvested" = bare soil. Month 0 = full season.
- Runtime: `CropField.tsx` splits a bed into ~400-plant blocks; each block picks LOD0/1/2 by camera distance.

## Photographic foliage (Nov 2026)
- Woods and hedges: crowns of leaf cards (`engine/foliage.ts`, `leafCloud` + `useLeafMaterial`): quads with the CC0 leaf
  atlas (diffuse + alpha mask), spherical normals, per-tree tint via instanceColor. Pines keep cones.
- Beds: `CropCarpet` in Scene.tsx + `canopy.ts`: 1-3 stacked layers (battery/medium/high) textured with rows of photo
  leaves tinted per crop (`LOOK`), fruit colour only at maturity. Rows use the same direction and spacing as the 3D plants.
  Far away (LOD2) the 3D plants are hidden and the carpet stands for them (`farHidden` in CropField).
- Crop and orchard leaves: triplanar photo leaf detail (`leafDetail.ts`), because the GLBs have no UVs. Brightness-only:
  it never changes the crop colour.
- Near plants (LOD0 150 cards, LOD1 40; fruit trees x2): `photoLeaves.ts` replaces the "leaves" mesh with photographic
  leaf cards scattered on that mesh's own surface (area-weighted), facing like it and taking its vertex colour, so the
  botanical shape and the crop colour stay the model's. Styles: "leaf" (single leaves: lettuce, cabbage, cucurbits),
  "spray" (leafy twigs: solanaceae, potato, bean, carrot, orchards, vines); cereals/maize keep their blades.

## Rotation in the planner

- Year strip: season_year ("Oggi", from crop_history) + next 4 years.
- Per year and plot: saved plan (`plans` in GET /rotation/farm, rows of planned_crops) else the proposal from
  `POST /rotation/plots/{id}/plan` (cache it with React Query; label it "Proposta").
- Changing a crop by hand: `POST /rotation/plots/{id}/check` with the earlier planned years, then re-check the later
  years of the same bed (see PlanView). Store `manual: true`.
- Saving: `PUT /rotation/plots/{id}/plans/{year}` for each year; the server fills missing verdicts.
- Rule levels shown with their badge: obbligatoria / disciplinare / buona pratica / suggerimento AI.
  Never show a recommendation as mandatory.

## Project save and versions (phase 5)
- «Salva progetto» = ONE request `PUT /api/v1/rotation/project` {layouts, plans, goals}: one transaction, all or nothing
  (unknown plot -> 404, bad part kind -> 400, nothing written). Drawings first (`_apply_layout` returns sent id -> saved
  id, so `tmp-…` parts keep their plans), then plans (`_apply_plan`, refresh_area: area = real area of the part as drawn
  now; a part not in the plot -> whole plot; missing verdict -> checked by the engine).
- Every save stores a `planner_revisions` row (alembic 0008): snapshot of drawings + plans of every plot (never crop
  history). The very first save also stores «Situazione prima del primo salvataggio». Max 30 kept.
  `GET /rotation/project/revisions`, `POST /rotation/project/revisions/{id}/restore` (years not in the version are
  removed; plots deleted since then are skipped and counted; a restore is itself a new version).
- Old per-plot endpoints (`/plots/{id}/layout`, `/plots/{id}/plans/{year}`) stay for the 2D editor and other clients.
- Unsaved planner changes are kept in localStorage `agroai.planner.draft.<farmId>` (offer «Riprendi / Scarta» on next
  open; removed when saved or fully undone) and a beforeunload warning protects them.

## Irrigation, greenhouses, paths

- Irrigation type comes from `plot_conditions.irrigation` (drip | sprinkler | furrow | manual | none). The scene draws
  drip lines along the rows (drip), sprinkler heads in the beds (sprinkler), furrows (furrow), nothing otherwise.
  It never adds irrigation the farmer did not declare.
- Section kinds: bed, path, access, water (tank / water point), no_crop, shade, greenhouse. A greenhouse is a section:
  crops planned in it are drawn under the tunnel.
- Paths and accesses: gravel colour, slightly below the beds.
- Sprinkler heads show rotating water jets (SprinklerJets) only when the quality profile has wind/animation on.
- Irrigation mains are `pipe` features (buried = dashed blue line, surface = grey pipe), drawn only if the farmer adds them.

## Irrigation advice and demo (Nov 2026)
- `backend/app/ml/agronomy/irrigation.py`: Kc ini/mid/end from FAO-56 Table 12 (same table as heights; every crop with a
  FAO height has a Kc; ranges -> middle value, noted), FAO TM4 field efficiencies (drip 0.90, sprinkler 0.75, surface
  0.60). Months in field from `rotation_planner.CALENDAR`; stages split evenly (indicative, stated). Need = Kc × ET0 −
  0.8 × rain (Open-Meteo ERA5 multi-year monthly means at the farm location, cached 6 h). System suggestion is level
  «suggerimento» (no source claimed) and is shown next to the system the farmer declared.
- `POST /rotation/plots/{id}/irrigation {year, assignments}` -> per bed: kc, months (stage, kc, et0, etc, rain_eff,
  net_mm, liters_week, gross with efficiency), peak, season_net_mm, sources, notes. No location -> Kc only, says why.
- Frontend: `IrrigationPanel.tsx` in Props («Impianti»), `IrrigationDemo.tsx` (drip drops + wet bulbs, sprinkler jets +
  wetted circle, furrow water advancing) for the beds of one plot; during the demo the foliage carpet is hidden to show
  the water. Labelled «animazione, non un calcolo idraulico».
- New farm elements (`Equipment.tsx`, kinds in rotation_features SPEC): greenhouse (tunnel / vetro / ombraio), net
  (antigrandine / ombreggiante / antinsetto), fence, equipment (trattore, motocoltivatore, atomizzatore, rimorchio, pompa,
  centralina), beehive, compost, solar. Pea has its own GLB (scripts/crops/crops.mjs `pea`).

## Performance

- Target: 60 fps desktop, 30 fps mid-range phone. Device pixel ratio capped at 1.5 on phones.
- InstancedMesh for every repeated part; at most ~6000 plants in the whole scene. Large fields use a larger visual
  spacing and bigger plants; the exaggeration factor is shown on screen.
- Lazy-load the planner (`React.lazy`): three.js must not be in the main bundle.
- Dispose geometries/materials on unmount; no per-frame React state updates (use refs in useFrame).
- Textures 1k JPG, repeat-wrapped; one HDRI at 1k for lighting.
- 2D mode = same scene with an orthographic top camera (no second renderer).

## AgroAI Farm Engine (planner/engine/)
- `quality.ts`: profiles high / medium / battery (dpr, shadow map, N8AO, grass, trees, plant budget, plant LOD distance,
  frameloop). "auto" = device guess + drei PerformanceMonitor stepping down; the choice is kept in localStorage.
- `terrain.ts`: TerrainSource interface. "demo" = procedural hills (always labelled as not real data); "dem" = real
  elevation grid (Copernicus GLO-30 / TINITALY) to plug in. The farm zone is always flat at y = 0.
- `Landscape.tsx`: terrain mesh (vertex colours + CC0 grass texture), wind-blown grass (instanced, shader sway),
  forests with 2-level LOD (re-assigned every 0.4 s). `FarmEngine.tsx`: sun + shadows, Sky, fog, HDRI fill, N8AO.
- Global React Query default refetches every 5 s: planner queries MUST set `refetchInterval: false`.
- Dev check: `window.__farmEngine` (fps, draw calls, triangles, shadows) is filled in development builds only.
- Sky = Poly Haven pure-sky HDRI as background + environment (`SKY_HDRI`, `SKY_ROTATION` in FarmEngine.tsx). The sun was
  measured in the file (47.9 deg elevation); `SUN_DIR` is that direction turned by the same rotation, so shadows match the sky.
  Changing the HDRI means re-measuring its sun.
- Post-processing: high = N8AO + light bloom + ACES + saturation/contrast + vignette; medium = grading only (no AO/bloom).
- `engine/Shrubs.tsx`: CC0 bush/herb photoscans scattered just outside the farm (scenery, not selectable); budget
  `shrubs`/`herbs` per profile. Each glTF mesh is one InstancedMesh variant.
- Buildings: one mesh per surface group (wall, plank, metal, roof, metalRoof, plain) with CC0 PBR textures; UVs projected in
  metres (`projectUV` in Structures.tsx, roofs along the slope).
- Measured on Intel UHD (integrated), Nov 2026 after the sky/texture update: high ~23-30 fps / 1.5-1.6 M tris (shadow pass
  included); medium 47 fps / ~0.58 M tris.
- After photo foliage (leaf-card trees, crop carpets): medium 56-57 fps / ~0.52 M tris; high ~24 fps / ~1.37 M tris on
  Intel UHD. Leaf cards cost overdraw (alpha test), not triangles.
