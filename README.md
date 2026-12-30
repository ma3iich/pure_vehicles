<details name="langue">
<summary><picture><img src="https://img.shields.io/badge/Langue-Fran%C3%A7ais-2ea44f?style=for-the-badge&labelColor=0D0D0D" alt="Français"></picture></summary>

<div align="center">

<sub>🧩 <b>Suite Pure</b> &nbsp;·&nbsp; <a href="https://github.com/ma3iich/pure-target">Pure-Target</a> &nbsp;·&nbsp; <a href="https://github.com/ma3iich/pure_inventory">Pure Inventory</a> &nbsp;·&nbsp; <a href="https://github.com/ma3iich/pure_clothing">Pure Clothing</a> &nbsp;·&nbsp; <b>Pure Vehicles</b></sub>

<img src="docs/banner.png" alt="Pure Vehicles" width="100%">

**99 véhicules lore friendly pour FiveM, prêts pour ton serveur RP.**<br>
Un dossier à glisser, une ligne dans `server.cfg`. Standalone, QBCore, Qbox ou ESX.

[![Version](https://img.shields.io/badge/version-V1-2ea44f)](https://github.com/ma3iich/pure_vehicles/releases)
[![FiveM](https://img.shields.io/badge/FiveM-resource-F26722?logo=fivem&logoColor=white)](https://fivem.net)
[![Framework](https://img.shields.io/badge/framework-standalone%20%7C%20QBCore%20%7C%20Qbox%20%7C%20ESX-6e7681)](#-installation)
[![YouTube](https://img.shields.io/badge/YouTube-%40ma3iich-red?logo=youtube&logoColor=white)](https://www.youtube.com/@ma3iich)
[![Discord](https://img.shields.io/badge/Discord-Aide-5865F2?logo=discord&logoColor=white)](https://discord.gg/73w9ZanWyv)

**[⬇️ Télécharger](https://github.com/ma3iich/pure_vehicles/releases/latest)** &nbsp;·&nbsp; **[🔑 Codes de spawn](docs/SPAWN-CODES.md)** &nbsp;·&nbsp; **[📄 Crédits](CREDITS.md)**

<sub>Fait par <a href="https://github.com/ma3iich">ma3iich</a></sub>

</div>

---

## 🎬 Aperçus

<table>
  <tr>
    <th width="50%">🚗 Berlines</th>
    <th width="50%">🚙 SUV et 4x4</th>
  </tr>
  <tr>
    <td>

<a href="https://github.com/user-attachments/assets/675890f4-4f29-4e51-a509-c5d35f8bb8a4"><img src="docs/preview/sedans.jpg" alt="Berlines — cliquer pour lire" width="100%"></a>

</td>
    <td>

<a href="https://github.com/user-attachments/assets/b8870e74-f4c7-4412-9bd2-a8837f2ac92c"><img src="docs/preview/suv-offroad.jpg" alt="SUV et 4x4 — cliquer pour lire" width="100%"></a>

</td>
  </tr>
  <tr>
    <th width="50%">🏎️ Sportives</th>
    <th width="50%">🚐 Utilitaires</th>
  </tr>
  <tr>
    <td>

<a href="https://github.com/user-attachments/assets/be9d491d-e4b0-4b09-a615-49d3fb0dbdd5"><img src="docs/preview/sports.jpg" alt="Sportives — cliquer pour lire" width="100%"></a>

</td>
    <td>

<a href="https://github.com/user-attachments/assets/3c881b53-3653-4a80-bd8f-b65b10668bb0"><img src="docs/preview/vans.jpg" alt="Utilitaires — cliquer pour lire" width="100%"></a>

</td>
  </tr>
  <tr>
    <th width="50%">🏍️ Motos</th>
    <th width="50%">🚚 Remorques</th>
  </tr>
  <tr>
    <td>

<a href="https://github.com/user-attachments/assets/003cc1fe-f5fb-495d-88fc-efb85fd9faa2"><img src="docs/preview/motorcycles.jpg" alt="Motos — cliquer pour lire" width="100%"></a>

</td>
    <td>

<a href="https://github.com/user-attachments/assets/86a0a5b5-0f66-48f7-a90a-db70ad92af7c"><img src="docs/preview/trailers.jpg" alt="Remorques — cliquer pour lire" width="100%"></a>

</td>
  </tr>
</table>

---

## ✨ Fonctionnalités

<!-- TODO: keep only what was tested in game with THIS pack -->
<table>
  <tr>
    <td width="50%">🚗 <b>99 véhicules</b><br><sub>Classés par catégorie, avec leur code de spawn.</sub></td>
    <td width="50%">🚪 <b>Portes, capots, coffres</b><br><sub>Les ouvrants s'ouvrent, y compris les hayons.</sub></td>
  </tr>
  <tr>
    <td width="50%">🚚 <b>Remorques</b><br><sub>Des remorques qui s'attellent aux véhicules prévus.</sub></td>
    <td width="50%">☀️ <b>Toits</b><br><sub>Capotes et toits ouvrants avec la touche de GTA V.</sub></td>
  </tr>
  <tr>
    <td width="50%">🏪 <b>Garage et concessionnaire</b><br><sub>Inscription automatique sur QBCore, Qbox et ESX.</sub></td>
    <td width="50%">📦 <b>Un seul dossier</b><br><sub>Rien à recopier véhicule par véhicule.</sub></td>
  </tr>
</table>

---

## 📋 Dépendances

| Ressource | Obligatoire |
| --- | --- |
| Serveur FiveM | ✅ |
| qb-core / qbx_core / es_extended | facultatif : garage et concessionnaire |

---

## 📦 Installation

1. Télécharge `r6m-vehicles-1.5.zip` depuis la [dernière version](https://github.com/ma3iich/pure_vehicles/releases/latest) et mets le dossier `[r6m-vehicles]` dans tes `resources` (garde les crochets).
2. Dans `server.cfg`, tout à la fin :
   ```cfg
   exec @r6m_vehicles/start.cfg
   sv_enforceGameBuild 3570
   ```
3. Redémarre le serveur **deux fois** (le 1er redémarrage ajoute les véhicules à ton framework), puis essaie `/car r6m_akane` ou un autre code de la [liste](docs/SPAWN-CODES.md).

---

## ⚙️ Configuration

Ouvre `r6m_vehicles/config.lua` pour changer les noms, prix et catégories, puis redémarre le serveur.

---

## 📊 Poids

| Catégorie | Véhicules | Mo |
| --- | --- | --- |
| 19 catégories / 19 categories | 99 | ~1100 |

---

## ❓ FAQ

**Je peux prendre seulement quelques véhicules ?**<br>
Oui : supprime les dossiers de véhicules que tu ne veux pas, garde toujours le dossier `r6m_vehicles`.

**D'où viennent les modèles ?**<br>
Tout est écrit dans [CREDITS.md](CREDITS.md).

**Un bug ?**<br>
Ouvre un ticket sur le [Discord](https://discord.gg/73w9ZanWyv).

---

## 📄 Licence

Partage, modification et usage libres (même commercial) tant que **ma3iich** est mentionné dans les crédits. Voir [LICENSE](LICENSE) et [CREDITS.md](CREDITS.md).

</details>

<details name="langue" open>
<summary><picture><img src="https://img.shields.io/badge/Language-English-2ea44f?style=for-the-badge&labelColor=0D0D0D" alt="English"></picture></summary>

<div align="center">

<sub>🧩 <b>Pure suite</b> &nbsp;·&nbsp; <a href="https://github.com/ma3iich/pure-target">Pure-Target</a> &nbsp;·&nbsp; <a href="https://github.com/ma3iich/pure_inventory">Pure Inventory</a> &nbsp;·&nbsp; <a href="https://github.com/ma3iich/pure_clothing">Pure Clothing</a> &nbsp;·&nbsp; <b>Pure Vehicles</b></sub>

<img src="docs/banner.png" alt="Pure Vehicles" width="100%">

**99 lore-friendly vehicles for FiveM, ready for your RP server.**<br>
One folder, one line in `server.cfg`. Standalone, QBCore, Qbox or ESX.

[![Version](https://img.shields.io/badge/version-V1-2ea44f)](https://github.com/ma3iich/pure_vehicles/releases)
[![FiveM](https://img.shields.io/badge/FiveM-resource-F26722?logo=fivem&logoColor=white)](https://fivem.net)
[![Framework](https://img.shields.io/badge/framework-standalone%20%7C%20QBCore%20%7C%20Qbox%20%7C%20ESX-6e7681)](#-installation-1)
[![YouTube](https://img.shields.io/badge/YouTube-%40ma3iich-red?logo=youtube&logoColor=white)](https://www.youtube.com/@ma3iich)
[![Discord](https://img.shields.io/badge/Discord-Support-5865F2?logo=discord&logoColor=white)](https://discord.gg/73w9ZanWyv)

**[⬇️ Download](https://github.com/ma3iich/pure_vehicles/releases/latest)** &nbsp;·&nbsp; **[🔑 Spawn codes](docs/SPAWN-CODES.md)** &nbsp;·&nbsp; **[📄 Credits](CREDITS.md)**

<sub>Made by <a href="https://github.com/ma3iich">ma3iich</a></sub>

</div>

---

## 🎬 Preview

<table>
  <tr>
    <th width="50%">🚗 Sedans</th>
    <th width="50%">🚙 SUVs and off-road</th>
  </tr>
  <tr>
    <td>

<a href="https://github.com/user-attachments/assets/675890f4-4f29-4e51-a509-c5d35f8bb8a4"><img src="docs/preview/sedans.jpg" alt="Sedans — click to play" width="100%"></a>

</td>
    <td>

<a href="https://github.com/user-attachments/assets/b8870e74-f4c7-4412-9bd2-a8837f2ac92c"><img src="docs/preview/suv-offroad.jpg" alt="SUVs and off-road — click to play" width="100%"></a>

</td>
  </tr>
  <tr>
    <th width="50%">🏎️ Sports cars</th>
    <th width="50%">🚐 Vans</th>
  </tr>
  <tr>
    <td>

<a href="https://github.com/user-attachments/assets/be9d491d-e4b0-4b09-a615-49d3fb0dbdd5"><img src="docs/preview/sports.jpg" alt="Sports cars — click to play" width="100%"></a>

</td>
    <td>

<a href="https://github.com/user-attachments/assets/3c881b53-3653-4a80-bd8f-b65b10668bb0"><img src="docs/preview/vans.jpg" alt="Vans — click to play" width="100%"></a>

</td>
  </tr>
  <tr>
    <th width="50%">🏍️ Motorcycles</th>
    <th width="50%">🚚 Trailers</th>
  </tr>
  <tr>
    <td>

<a href="https://github.com/user-attachments/assets/003cc1fe-f5fb-495d-88fc-efb85fd9faa2"><img src="docs/preview/motorcycles.jpg" alt="Motorcycles — click to play" width="100%"></a>

</td>
    <td>

<a href="https://github.com/user-attachments/assets/86a0a5b5-0f66-48f7-a90a-db70ad92af7c" ><img src="docs/preview/trailers.jpg" alt="Trailers — click to play" width="100%"></a>

</td>
  </tr>
</table>

---

## ✨ Features

<!-- TODO: keep only what was tested in game with THIS pack -->
<table>
  <tr>
    <td width="50%">🚗 <b>99 vehicles</b><br><sub>Sorted by category, each with its spawn code.</sub></td>
    <td width="50%">🚪 <b>Doors, hoods, trunks</b><br><sub>They open, tailgates included.</sub></td>
  </tr>
  <tr>
    <td width="50%">🚚 <b>Trailers</b><br><sub>Trailers that hitch to the matching vehicles.</sub></td>
    <td width="50%">☀️ <b>Roofs</b><br><sub>Soft tops and sunroofs with the GTA V key.</sub></td>
  </tr>
  <tr>
    <td width="50%">🏪 <b>Garage and dealership</b><br><sub>Added automatically on QBCore, Qbox and ESX.</sub></td>
    <td width="50%">📦 <b>One folder</b><br><sub>No per-vehicle copy and paste.</sub></td>
  </tr>
</table>

---

## 📋 Dependencies

| Resource | Required |
| --- | --- |
| FiveM server | ✅ |
| qb-core / qbx_core / es_extended | optional: garage and dealership |

---

## 📦 Installation

1. Download `r6m-vehicles-1.5.zip` from the [latest release](https://github.com/ma3iich/pure_vehicles/releases/latest) and put the `[r6m-vehicles]` folder into your `resources` (keep the brackets).
2. In `server.cfg`, at the very end:
   ```cfg
   exec @r6m_vehicles/start.cfg
   sv_enforceGameBuild 3570
   ```
3. Restart the server **twice** (the 1st restart adds the vehicles to your framework), then try `/car r6m_akane` or another code from the [list](docs/SPAWN-CODES.md).

---

## ⚙️ Configuration

Open `r6m_vehicles/config.lua` to change names, prices and categories, then restart the server.

---

## 📊 Size

| Category | Vehicles | MB |
| --- | --- | --- |
| 19 catégories / 19 categories | 99 | ~1100 |

---

## ❓ FAQ

**Can I use only a few vehicles?**<br>
Yes: delete the vehicle folders you do not want, always keep the `r6m_vehicles` folder.

**Where do the models come from?**<br>
Everything is listed in [CREDITS.md](CREDITS.md).

**Found a bug?**<br>
Open a ticket on [Discord](https://discord.gg/73w9ZanWyv).

---

## 📄 License

Free to share, modify and use (even commercially) as long as **ma3iich** is credited. See [LICENSE](LICENSE) and [CREDITS.md](CREDITS.md).

</details>
