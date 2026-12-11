<img src="apps/id7_cockpit_plus/icon.png" width="76" align="right" alt="Cockpit+">

# Cockpit+ (EN/RO) for BMW iDrive 7 (`id7_cockpit_plus`)

**FullView navigation and digital cockpit for BMW iDrive 7 (MGU, KOMBI4 cluster + HUD), in English and Romanian.**
[English](#english) | [Română](#romana)

This repository is a fork of [Hyperionism/idrive7-cockpit-plus](https://github.com/Hyperionism/idrive7-cockpit-plus)
(Cockpit+ 0.9.26) with:

- **English by default**, and a **Romanian** translation (no diacritics, so it shows on the cluster's fonts too);
- the language menu: **English**, **Romana**, Simplified Chinese, Traditional Chinese (no "Auto");
- the **cluster map kept during phone calls** (the original hides it for the call);
- the phone call state shown on the diagnostics page (`call=…`).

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

1. Connect the head unit to Wi-Fi or a phone hotspot and open **MGU Store → Settings → Sources**.
2. Add this repository as a source:

   ```text
   profrank0/idrive7-cockpit-plus
   ```

   on its default branch (`main`). The Store reads `mgu-repo.json`: the tools and Maps on cluster come prebuilt from
   [`prebuilt/`](prebuilt), and the car builds Cockpit+ from this source (it needs the Store's Python, installed with
   the updater).

   Or add the catalog URL (HTTPS), where nothing is built on the car:

   ```text
   https://raw.githubusercontent.com/profrank0/idrive7-cockpit-plus/main/mgu-catalog/catalog.json
   ```

   No internet in the car: copy the `mgu-catalog` folder to a USB stick as `mgu-repo/cockpit/` and open
   **MGU Store → USB**.
3. If the car already has `cluster-render`, `waze-on-cluster` or **Maps on cluster** from another source
   (robertnisipeanu, Hyperionism, TheoneLT83), remove them first in **MGU Store → Installed**, in this order:
   Maps on cluster (app), `waze-on-cluster`, `cluster-render`. The ids are the same, so only one of each can be
   installed.
4. Install **Cockpit+ (EN/RO)**. The Store installs `cluster-render`, `waze-on-cluster` and `cockpit-fullview` first.
   Optional: **Maps on cluster** (CarPlay / Android Auto patch control).
5. Restart the head unit once (hold the volume knob for about 30 seconds).
6. Car settings: **Instrument cluster → Central display area → Map view**.

### Components

| Component | Kind | Version | Purpose |
| :--- | :--- | :--- | :--- |
| **`id7_cockpit_plus`** | App | `0.9.27` | **Cockpit+ (EN/RO)**: FullView map, Center Small Map and Pure Stock modes, speedometer, right-side BC cards, turn card and ETA, HUD, Position Studio |
| **`cluster-render`** | Tool | `2.9.9` | Cluster/HUD compositor (`1632x720`, host layers, GPU text layers, feathered KOMBI4 bezel mask) |
| **`waze-on-cluster`** | Tool | `2.9.7` | CarPlay / Android Auto map decoder for the cluster (`1632x720`, centred safe area, standby keep-alive) and HUD |
| **`cockpit-fullview`** | Tool | `1.1.0` | Repairs conflicting `cluster-render.local.conf` overrides, reversibly |
| **`robertn_waze_cluster`** | App *(optional)* | `0.6.17` | *Maps on cluster* iDrive app (knows the `1632x720` FullView patch) |
| **`mgu-render`** | Tool *(optional)* | `0.6.26` | GPU renderer (from `robertnisipeanu/mgu-store`) |

Everything except `id7_cockpit_plus` is unchanged from Hyperionism's v0.9.26 release.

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

The build writes `dist/id7_cockpit_plus@0.9.27.tgz`. Its content is the package in `mgu-catalog/`.
The Romanian dictionary is `vendor/cauliflowermossgrape-idrive7-apps/kit/runtime/locales/ro.tsv` / `ro.json`
(`English<TAB>Romanian`).

---

<a id="romana"></a>

## Română

**Cockpit+** afișează harta CarPlay / Android Auto pe tot bordul (FullView) la BMW cu iDrive 7 (MGU, bord KOMBI4 +
HUD), cu vitezometru, carduri în dreapta, card de viraj și ora sosirii, alerte și HUD. Se instalează din **MGU Store**.

Ce aduce această versiune față de Cockpit+ 0.9.26 (Hyperionism):

- **engleza implicită** și **traducerea în română** (fără diacritice, ca să se vadă și pe bord);
- meniul de limbă: **English**, **Romana**, chineză simplificată, chineză tradițională;
- **harta rămâne pe bord în timpul apelurilor**;
- starea apelului pe pagina de diagnoză (`call=…`).

> [!IMPORTANT]
> Nu dezinstala niciodată `mgu-store` sau `mgu-deploy`.

### Instalare

1. Conectează mașina la internet (Wi-Fi sau hotspot de pe telefon) și deschide **MGU Store → Settings → Sources**.
2. Adaugă ca sursă acest repo:

   ```text
   profrank0/idrive7-cockpit-plus
   ```

   pe branch-ul implicit (`main`). Tool-urile și Maps on cluster vin gata compilate din [`prebuilt/`](prebuilt), iar
   mașina construiește Cockpit+ din sursă (are nevoie de Python-ul din MGU Store, instalat cu updater-ul).

   Sau adaugă adresa catalogului (HTTPS), unde mașina nu construiește nimic:

   ```text
   https://raw.githubusercontent.com/profrank0/idrive7-cockpit-plus/main/mgu-catalog/catalog.json
   ```

   Fără internet în mașină: copiază folderul `mgu-catalog` pe un stick ca `mgu-repo/cockpit/` și deschide
   **MGU Store → USB**.
3. Dacă mașina are deja `cluster-render`, `waze-on-cluster` sau **Maps on cluster** din altă sursă (robertnisipeanu,
   Hyperionism, TheoneLT83), șterge-le întâi din **MGU Store → Installed**, în ordinea: Maps on cluster (aplicația),
   `waze-on-cluster`, `cluster-render`.
4. Instalează **Cockpit+ (EN/RO)**. Store-ul aduce singur `cluster-render`, `waze-on-cluster` și `cockpit-fullview`.
   Opțional: **Maps on cluster**.
5. Repornește iDrive o dată (ține apăsat butonul de volum cam 30 de secunde).
6. În setările mașinii: **Instrument cluster → Central display area → Map view**.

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
  [`robertnisipeanu/idrive-apps`](https://github.com/robertnisipeanu/idrive-apps) and
  [`robertnisipeanu/mgu-store`](https://github.com/robertnisipeanu/mgu-store).
- `id7_cockpit_plus`, `waze-on-cluster`, `robertn_waze_cluster`: **GPL-3.0-only / GPL-3.0-or-later**
- `cluster-render` client/protocol/kit: **MPL-2.0**; service: **GPL-3.0-or-later**
- `mgu-render`: **GPL-3.0 / MIT**
