# Cockpit+ (EN/RO) - MGU Store catalog

Everything needed to install Cockpit+ on a BMW with iDrive 7 (MGU) from MGU Store:

| Component | Version | |
|---|---|---|
| Cockpit+ (EN/RO) `id7_cockpit_plus` | 0.9.27 | Hyperionism's Cockpit+ 0.9.26 + English by default, Romanian, the cluster map kept during phone calls |
| `cluster-render` | 2.9.9 | from Hyperionism's v0.9.26 release |
| `waze-on-cluster` | 2.9.7 | from Hyperionism's v0.9.26 release |
| `cockpit-fullview` | 1.1.0 | from Hyperionism's v0.9.26 release |
| Maps on cluster `robertn_waze_cluster` | 0.6.17 | optional, from Hyperionism's v0.9.26 release |
| `mgu-render` | 0.6.26 | optional, from Hyperionism's v0.9.26 release |

## Install

The simplest: add `profrank0/idrive7-cockpit-plus` as a source (the repository's `mgu-repo.json` lists the same
components, the tools prebuilt in `prebuilt/`). This catalog is the alternative where nothing is built on the car:

1. MGU Store -> Settings -> Sources -> add the catalog URL (HTTPS):

   ```
   https://raw.githubusercontent.com/profrank0/idrive7-cockpit-plus/main/mgu-catalog/catalog.json
   ```

   Or copy this folder to a USB stick as `mgu-repo/cockpit/` (catalog.json, the .tgz and .png files) and open
   MGU Store -> USB.
2. If the car already has `cluster-render`, `waze-on-cluster` or Maps on cluster from another source
   (robertnisipeanu, Hyperionism, TheoneLT83), remove them first in MGU Store -> Installed, in this order:
   Maps on cluster (app), `waze-on-cluster`, `cluster-render`. The ids are the same, so only one of each can be
   installed.
3. Install **Cockpit+ (EN/RO)**. The Store installs `cluster-render`, `waze-on-cluster` and `cockpit-fullview`
   from this catalog first.
4. Optional: **Maps on cluster** from this catalog.
5. Restart the head unit (hold the volume knob about 30 s).
6. Car settings: Instrument cluster -> Central display area -> Map view.

## Instalare (RO)

1. MGU Store -> Settings -> Sources -> adauga adresa catalogului (HTTPS) de mai sus, sau copiaza folderul pe un stick
   ca `mgu-repo/cockpit/` si deschide MGU Store -> USB.
2. Daca masina are deja `cluster-render`, `waze-on-cluster` sau Maps on cluster din alta sursa, sterge-le intai, in
   ordinea: Maps on cluster (aplicatia), `waze-on-cluster`, `cluster-render`.
3. Instaleaza **Cockpit+ (EN/RO)**; Store-ul aduce singur restul componentelor.
4. Optional: **Maps on cluster** din acest catalog.
5. Restart iDrive (butonul de volum tinut ~30 s).
6. In setarile masinii: Instrument cluster -> Central display area -> Map view.

Source: [Hyperionism/idrive7-cockpit-plus](https://github.com/Hyperionism/idrive7-cockpit-plus) (GPL-3.0), based on
[robertnisipeanu/idrive-apps](https://github.com/robertnisipeanu/idrive-apps).
