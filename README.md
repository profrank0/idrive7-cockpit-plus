<img src="apps/id7_cockpit_plus/icon.png" width="76" align="right" alt="Cockpit+">

# Cockpit+ (EN/RO) for BMW iDrive 7 (`id7_cockpit_plus`)

**FullView navigation and digital cockpit for BMW iDrive 7 (MGU, KOMBI4 cluster + HUD), in English and Romanian.**
[English](#english) | [Română](#romana)

This repository is a fork of [Hyperionism/idrive7-cockpit-plus](https://github.com/Hyperionism/idrive7-cockpit-plus)
(Cockpit+ 0.9.29) with:

- **English by default**, and a **Romanian** translation (no diacritics, so it shows on the cluster's fonts too);
- the language menu: **English**, **Romana**, Simplified Chinese, Traditional Chinese (no "Auto");
- the **cluster map kept during phone calls** (the original hides it for the call);
- the phone call state shown on the diagnostics page (`call=…`).

New in Hyperionism's 0.9.29 (included here): *Efficiency* right-side card with a curved consumption graph,
*Vehicle Health* card (tires and temperatures), media bar for petrol/diesel cars, red warning thresholds you set for
oil, coolant and gearbox temperature, the album line on the media card, a guard that stops reading from the car when
it is parked (so the body module can sleep and the battery is not drained), better language detection, media and
Android Auto fixes, and the new `cluster-render` 2.9.11, `waze-on-cluster` 2.9.8 and Maps on cluster 0.7.1.

Everything needed to install it is in this repository: add `profrank0/idrive7-cockpit-plus` as a source in MGU Store
(the tools are prebuilt in [`prebuilt/`](prebuilt)), or use the ready catalog in [`mgu-catalog/`](mgu-catalog/README.md).

---

<a id="english"></a>

## English

**Cockpit+** is an open-source, read-only (UDS) FullView navigation and digital cockpit suite for BMW iDrive 7
(MGU / KOMBI4 + HUD), installed from **MGU Store**. It puts the CarPlay / Android Auto map across the cluster
(`1632x720`) with calibrated cluster and HUD widgets.

> [!IMPORTANT]
> Never uninstall `mgu-store` or `mgu-deploy`. Tested by the author on a BMW G30 (iDrive 7, KOMBI4, CarPlay) with the
> Hyperionism components; the Romanian build was tested in the head-unit simulator.

### Install

**Quick start**

1. **MGU Store → Settings → Sources** → add `profrank0/idrive7-cockpit-plus` (branch `main`).
2. If the car already has `cluster-render` or `waze-on-cluster` from another source, remove them first
   (see below).
3. Install **Cockpit+ (EN/RO)**, then restart iDrive.

The car must be online (Wi-Fi or a phone hotspot). The Store reads `mgu-repo.json`: the tools and Maps on cluster come
prebuilt from [`prebuilt/`](prebuilt), and the car builds Cockpit+ from this source (with the Store's Python,
installed with the updater). Then, in the car's settings: **Instrument cluster → Central display area → Map view**.

#### Already have Waze on cluster / Maps on cluster (robertnisipeanu or another source)?

MGU Store's default source (robertnisipeanu), Hyperionism and TheoneLT83 all publish **Cluster renderer**
(`cluster-render`), **Maps on cluster** the tool (`waze-on-cluster`) and **Maps on cluster** the app
(`robertn_waze_cluster`) under the **same ids**. A car can have only one of each, and the Store updates each only from
the source that installed it. Cockpit+ needs this repository's versions (`cluster-render` 2.9.11,
`waze-on-cluster` 2.9.8), so:

1. **MGU Store → Installed** → remove, in this order:
   1. **Cockpit+** (if installed from another source)
   2. **Maps on cluster** (the app)
   3. **Cockpit+ FullView Companion** (if installed from another source)
   4. **Maps on cluster** (the tool, `waze-on-cluster`)
   5. **Cluster renderer** (`cluster-render`)
2. **Keep** everything else: **MGU Store**, **Deploy tool**, **Renderer** (`mgu-render`), **Python**, **Updater**,
   **App privacy**, **Internet uplink**, **Controller gate** and your other apps. Never remove `mgu-store` or
   `mgu-deploy`.
3. Add `profrank0/idrive7-cockpit-plus` as a source and install **Cockpit+ (EN/RO)**: the Store installs
   `cluster-render`, `waze-on-cluster` and `cockpit-fullview` from this repository first. Optional: **Maps on
   cluster** (the app) from this repository too, to control the CarPlay / Android Auto patch.
4. Restart iDrive (hold the volume knob for about 30 seconds).

After this, the other sources' rows for these components show **Not installable**: that is expected (the installed
ones belong to this repository). You can remove the other source in **Settings → Sources** if you don't use any
other app from it. To go back, remove the same components and install them from the other source.

#### Other ways to install

- **Catalog URL** (HTTPS; nothing is built on the car), as a source in **Settings → Sources**:

  ```text
  https://raw.githubusercontent.com/profrank0/idrive7-cockpit-plus/main/mgu-catalog/catalog.json
  ```

- **USB stick** (no internet in the car): copy the [`mgu-catalog`](mgu-catalog) folder to the stick as
  `mgu-repo/cockpit/` and open **MGU Store → USB**.

### Components

| Component | Kind | Version | Purpose |
| :--- | :--- | :--- | :--- |
| **`id7_cockpit_plus`** | App | `0.9.31` | **Cockpit+ (EN/RO)**: FullView map, Center Small Map and Pure Stock modes, speedometer, right-side BC cards, turn card and ETA, HUD, Position Studio |
| **`cluster-render`** | Tool | `2.9.11` | Cluster/HUD compositor (`1632x720`, host layers, GPU text layers, feathered KOMBI4 bezel mask) |
| **`waze-on-cluster`** | Tool | `2.9.8` | CarPlay / Android Auto map decoder for the cluster (`1632x720`, centred safe area, standby keep-alive) and HUD |
| **`cockpit-fullview`** | Tool | `1.1.0` | Repairs conflicting `cluster-render.local.conf` overrides, reversibly |
| **`robertn_waze_cluster`** | App *(optional)* | `0.7.1` | *Maps on cluster* iDrive app (knows the `1632x720` FullView patch) |

Everything except `id7_cockpit_plus` is unchanged from Hyperionism's v0.9.29 release. `mgu-render` is no longer part of the suite (as upstream): the Renderer that MGU Store installs itself is the one to keep.

### Features

- **Three map modes**: **FullView** (default; the map across the cluster, feathered round the dials), **Center Small
  Map** (BMW's own `0x100` map window with Cockpit+'s widgets) and **Pure Stock Map** (BMW's map and BC card; the HUD
  stays on).
- **Speedometer** on the GPU text layer, with Sport Italic / Sport Bold / Classic BMW fonts, four sizes, optional
  speed offset, and an optional frameless background.
- **Right-side BC cards**, switched with the BC button: media (album art, lyrics; CarPlay, Bluetooth, USB, Android
  Auto), trip and powertrain, tyre pressure and temperature with alerts, PHEV charging finish time.
- **Turn card and arrival (ETA) capsule** from the car's route guidance (BMW navigation, and CarPlay apps that send
  guidance to the car, such as Apple Maps).
- **Smart alerts**: TPMS, 12 V battery, gearbox temperature.
- **HUD**: navigation, lead-car headway, three lines of readings.
- **Widget Position Studio**: move each widget in 2 / 10 / 30 px steps.
- **Live Telemetry & Diagnostics** page (renderer, map host, navigation, call state).

### Build from source

```sh
python3 vendor/cauliflowermossgrape-idrive7-apps/kit/tools/build.py --app-root . --language en --omit-sdk id7_cockpit_plus
REQUIRE_DIST=1 node test/run_tests.js
```

The build writes `dist/id7_cockpit_plus@0.9.31.tgz`. Its content is the package in `mgu-catalog/`.
The Romanian dictionary is `vendor/cauliflowermossgrape-idrive7-apps/kit/runtime/locales/ro.tsv` / `ro.json`
(`English<TAB>Romanian`).

---

<a id="romana"></a>

## Română

**Cockpit+** afișează harta CarPlay / Android Auto pe tot bordul (FullView) la BMW cu iDrive 7 (MGU, bord KOMBI4 +
HUD), cu vitezometru, carduri în dreapta, card de viraj și ora sosirii, alerte și HUD. Se instalează din **MGU Store**.

Ce aduce această versiune față de Cockpit+ 0.9.29 (Hyperionism):

- **engleza implicită** și **traducerea în română** (fără diacritice, ca să se vadă și pe bord);
- meniul de limbă: **English**, **Romana**, chineză simplificată, chineză tradițională;
- **harta rămâne pe bord în timpul apelurilor**;
- starea apelului pe pagina de diagnoză (`call=…`).

Nou în 0.9.29 de la Hyperionism (inclus aici): cardul *Eficiență* cu grafic curbat al consumului, cardul *Starea
mașinii* (anvelope și temperaturi), bară media la motoarele pe benzină/diesel, praguri de avertizare roșie alese de
tine pentru ulei, lichid de răcire și cutia de viteze, rândul cu albumul pe cardul media, o protecție care oprește
citirile din mașină când e parcată (ca modulul de caroserie să intre în somn și să nu descarce bateria), detectarea
limbii mai bună, reparații media și Android Auto, plus `cluster-render` 2.9.11, `waze-on-cluster` 2.9.8 și Maps on
cluster 0.7.1.

> [!IMPORTANT]
> Nu dezinstala niciodată `mgu-store` sau `mgu-deploy`.

### Instalare

**Pe scurt**

1. **MGU Store → Settings → Sources** → adaugă `profrank0/idrive7-cockpit-plus` (branch `main`).
2. Dacă mașina are deja `cluster-render` sau `waze-on-cluster` din altă sursă, șterge-le întâi (vezi mai jos).
3. Instalează **Cockpit+ (EN/RO)**, apoi repornește iDrive.

Mașina trebuie să fie online (Wi-Fi sau hotspot de pe telefon). Tool-urile și Maps on cluster vin gata compilate din
[`prebuilt/`](prebuilt), iar mașina construiește Cockpit+ din sursă (cu Python-ul din MGU Store, instalat cu
updater-ul). La final, în setările mașinii: **Instrument cluster → Central display area → Map view**.

#### Ai deja Waze on cluster / Maps on cluster (de la robertnisipeanu sau din altă sursă)?

Sursa implicită a MGU Store (robertnisipeanu), Hyperionism și TheoneLT83 publică toate **Cluster renderer**
(`cluster-render`), **Maps on cluster** tool-ul (`waze-on-cluster`) și **Maps on cluster** aplicația
(`robertn_waze_cluster`) **cu aceleași nume interne**. Pe mașină poate exista doar câte una din fiecare, iar Store-ul o
actualizează doar din sursa de unde a instalat-o. Cockpit+ are nevoie de versiunile din acest repo (`cluster-render`
2.9.11, `waze-on-cluster` 2.9.8), deci:

1. **MGU Store → Installed** → șterge, în ordinea asta:
   1. **Cockpit+** (dacă e instalat din altă sursă)
   2. **Maps on cluster** (aplicația)
   3. **Cockpit+ FullView Companion** (dacă e instalat din altă sursă)
   4. **Maps on cluster** (tool-ul, `waze-on-cluster`)
   5. **Cluster renderer** (`cluster-render`)
2. **Păstrează** tot restul: **MGU Store**, **Deploy tool**, **Renderer** (`mgu-render`), **Python**, **Updater**,
   **App privacy**, **Internet uplink**, **Controller gate** și celelalte aplicații. Nu șterge niciodată `mgu-store`
   sau `mgu-deploy`.
3. Adaugă sursa `profrank0/idrive7-cockpit-plus` și instalează **Cockpit+ (EN/RO)**: Store-ul aduce întâi singur
   `cluster-render`, `waze-on-cluster` și `cockpit-fullview` din acest repo. Opțional: și **Maps on cluster**
   (aplicația) din acest repo, pentru controlul patch-ului CarPlay / Android Auto.
4. Repornește iDrive (ține apăsat butonul de volum cam 30 de secunde).

După asta, la celelalte surse componentele astea apar **Not installable**: e normal (cele instalate țin de acest
repo). Poți șterge cealaltă sursă din **Settings → Sources** dacă nu mai folosești nimic din ea. Ca să revii, ștergi
aceleași componente și le instalezi din cealaltă sursă.

#### Alte variante de instalare

- **Adresa catalogului** (HTTPS; mașina nu construiește nimic), ca sursă în **Settings → Sources**:

  ```text
  https://raw.githubusercontent.com/profrank0/idrive7-cockpit-plus/main/mgu-catalog/catalog.json
  ```

- **Stick USB** (fără internet în mașină): copiază folderul [`mgu-catalog`](mgu-catalog) pe stick ca
  `mgu-repo/cockpit/` și deschide **MGU Store → USB**.

### Bine de știut

- **Cardul cu ora sosirii (ETA)** apare doar când aplicația de navigație trimite ghidarea către mașină: navigația
  BMW sau Apple Maps prin CarPlay. Waze și Google Maps nu o trimit.
- **După Disable → Enable** din Cockpit+, harta mare revine doar după un restart al iDrive.
- **Viteza și cardul Media** din modul FullView sunt desenate de Cockpit+, pentru că harta acoperă locul celor BMW.
  Originalele BMW revin în modul **Pure Stock Map**.

---

## Credits & License

- Cockpit+ by [Hyperionism](https://github.com/Hyperionism/idrive7-cockpit-plus); built upon
  [`chyiz/idrive7-cluster-plus`](https://github.com/chyiz/idrive7-cluster-plus),
  [`cauliflowermossgrape/idrive7-apps`](https://github.com/cauliflowermossgrape/idrive7-apps),
  [`robertnisipeanu/idrive-apps`](https://github.com/robertnisipeanu/idrive-apps).
- `id7_cockpit_plus`, `waze-on-cluster`, `robertn_waze_cluster`: **GPL-3.0-only / GPL-3.0-or-later**
- `cluster-render` client/protocol/kit: **MPL-2.0**; service: **GPL-3.0-or-later**
