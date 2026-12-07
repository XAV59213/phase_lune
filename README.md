<p align="center"><img src="https://raw.githubusercontent.com/XAV59213/phase_lune/main/custom_components/phase_lune/brand/logo.png" alt="Phase de la Lune" width="400"></p>

# 🌙 Phase de la Lune / Moon Phase — Home Assistant

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-orange.svg)](https://hacs.xyz) [![Release](https://img.shields.io/github/v/release/XAV59213/phase_lune?label=release)](https://github.com/XAV59213/phase_lune/releases/latest) [![Hassfest](https://img.shields.io/github/actions/workflow/status/XAV59213/phase_lune/hassfest.yml?branch=main&label=Hassfest&logo=github)](https://github.com/XAV59213/phase_lune/actions/workflows/hassfest.yml) [![HACS validation](https://img.shields.io/github/actions/workflow/status/XAV59213/phase_lune/hacs.yml?branch=main&label=HACS%20validation&logo=github)](https://github.com/XAV59213/phase_lune/actions/workflows/hacs.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) [![Downloads](https://img.shields.io/github/downloads/XAV59213/phase_lune/total.svg?label=Downloads)](https://github.com/XAV59213/phase_lune/releases) [![Version](https://img.shields.io/github/v/release/XAV59213/phase_lune?label=VERSION&color=blue)](https://github.com/XAV59213/phase_lune/releases/latest) [![Home Assistant](https://img.shields.io/badge/HOME%20ASSISTANT-%3E%3D2024.12.0-41BDF5.svg)](https://www.home-assistant.io) [![GitHub Stars](https://img.shields.io/github/stars/XAV59213/phase_lune?style=social)](https://github.com/XAV59213/phase_lune/stargazers)

[![Discuter sur Forum Domotique](docs/badges/forum-domotique-badge-40.svg)](https://forumdomotique.com/forums/topic/4094-%F0%9F%8C%99-phase-de-la-lune-la-lune-son-illumination-et-une-anecdote-par-jour-dans-home-assistant/) [![Découvre ma vitrine](docs/badges/vitrine-badge-40.svg)](https://xav59213.github.io/forumdomotique/)

📖 Guide complet en français sur [la page Phase de la Lune de ma vitrine](https://xav59213.github.io/forumdomotique/sujets/4094-phase-de-la-lune-la-lune-son-illumination-et-une-anecdote-par-jour-dans-home-ass/messages.html) · [toutes mes intégrations](https://xav59213.github.io/forumdomotique/mes-integrations/)

[![Buy Me A Coffee](https://img.buymeacoffee.com/button-api/?text=xav59213&emoji=&slug=xav59213&button_colour=5F7FFF&font_colour=ffffff&font_family=Cookie&outline_colour=000000&coffee_colour=FFDD00)](https://www.buymeacoffee.com/xav59213)

## Via HACS (recommandé)

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=XAV59213&repository=phase_lune&category=integration)

[![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=phase_lune)


**[🇫🇷 Français](#-français) · [🇬🇧 English](#-english)**

<p align="center">
  <img src="https://raw.githubusercontent.com/XAV59213/phase_lune/main/docs/images/card-preview.jpg" alt="Carte Phase de la Lune" width="360">
  &nbsp;
  <img src="https://raw.githubusercontent.com/XAV59213/phase_lune/main/docs/images/device-sensors.jpg" alt="Capteurs Phase de la Lune" width="360">
  <img src="https://raw.githubusercontent.com/XAV59213/phase_lune/main/docs/images/config-country.jpg" alt="Réglage pays" width="360">

</p>

---

> **1.3.0** : les entity_id ne sont plus imposés ni modifiés par l’intégration. Home Assistant les génère à partir du nom de l’appareil « Phase de la Lune » et du nom traduit du capteur (ex. `sensor.phase_de_la_lune_phase`) ; les installations existantes gardent leurs ids actuels (unique_id inchangés) et vous pouvez les renommer librement. Les ids `sensor.phase_lune…` ci-dessous ne sont que des exemples : utilisez ceux affichés dans *Paramètres → Entités*. La carte détecte automatiquement les capteurs si `entity` est vide.

## 🌍 Pays / hémisphère (1.2.0)
À l’installation, choisissez votre **pays** (défaut **France**) ; modifiable ensuite via *Configurer*. La phase (nom, illumination) est la même partout ; dans l’**hémisphère sud**, l’image est inversée (croissant ↔ décroissant). Attributs : `country`, `hemisphere`, `image_slug` (utilisez `image_slug` pour l’image : `/phase_lune/moon_phases/{{ state_attr('sensor.phase_lune_slug','image_slug') }}.png`). En France : aucun changement, image = état.

## 🇫🇷 Français

### Description
Intégration Home Assistant qui calcule **localement** (sans API, sans dépendance) la phase de la lune, son illumination et un texte poétique en français.

### Fonctionnalités
- **4 capteurs** (phase image, phase FR, illumination, anecdote du jour — ids d’exemple, voir note 1.3.0) :
  - `sensor.phase_lune_slug` → slug anglais (nom des images PNG) ; attributs `illumination`, `age_days`, `phase_fr`, `poetic`
  - `sensor.phase_lune` → libellé français ; attributs `illumination`, `age_days`, `phase_slug`, `poetic`
- **Illumination** en % (0–100) et âge lunaire équivalent en jours
- **Textes poétiques** pour chaque phase
- Icônes `mdi:moon-*` dynamiques, traductions FR/EN, configuration UI en un clic

### Carte Lovelace custom (1.1.0)
La carte `custom:phase-lune-card` est **chargée automatiquement** par l’intégration (aucune ressource à ajouter). Fond sombre hexagones, grande image de lune, phase actuelle, texte poétique (4 par phase, rotation quotidienne) et **anecdote du jour** (365 anecdotes uniques FR/EN, une par jour de l’année).

Tableau de bord → Modifier → Ajouter une carte → cherchez « Phase de la Lune », ou en YAML :
```yaml
type: custom:phase-lune-card
title: Phase de la Lune
entity: sensor.phase_lune
image_path: /phase_lune/moon_phases   # PNG incluses dans l'intégration (aucune copie)
language: fr                     # ou en
show_illumination: true
show_anecdote: true
```
Nouveaux attributs : `anecdote`, `anecdote_en`, `day_of_year`, `poetic_en`, `poetics`.

### Installation (HACS)


1. HACS → Intégrations → ⋮ → **Dépôts personnalisés**
2. Ajouter `https://github.com/XAV59213/phase_lune`, catégorie **Intégration**
3. Installer **Phase de la Lune**, puis redémarrer Home Assistant

Prérequis : Home Assistant **2024.12** ou plus récent, HACS (ou installation manuelle).

Installation manuelle : copier `custom_components/phase_lune` dans `config/custom_components/`.

### Configuration
Paramètres → Appareils et services → **Ajouter une intégration** → « Phase de la Lune ». Un seul paramètre : **Pays** (défaut France), qui fixe l'hémisphère (seule l'image est inversée au sud). Modifiable ensuite via **Configurer** ou **Reconfigurer** (l'intégration se recharge). Diagnostics téléchargeables (pays, hémisphère, version, état du calcul ; aucune donnée personnelle). Instance unique : un second ajout est refusé.

### Suppression
1. Paramètres → Appareils et services → Phase de la Lune → ⋮ → **Supprimer** (retire l'entrée, l'appareil et les 4 capteurs).
2. Optionnel : HACS → Phase de la Lune → ⋮ → **Supprimer**, puis redémarrer Home Assistant (la carte n'est plus chargée ; retirer les cartes `custom:phase-lune-card` de vos tableaux de bord).

### Précision et limites
- Phase et illumination calculées localement depuis l'élongation vraie Lune−Soleil (formules de Meeus), vérifiées sur 249 instants officiels USNO (écart ≈ 2 min). Détails : [docs/PRECISION.md](https://github.com/XAV59213/phase_lune/blob/main/docs/PRECISION.md).
- Quartiers / pleine / nouvelle lune : fenêtre d'environ ±11 à ±14 h autour de l'instant exact (convention de l'intégration Moon du core).
- `age_days` (conservé pour compatibilité) est depuis 1.3.2 un **âge équivalent** (élongation ÷ 360 × 29,53 j), et non le temps réellement écoulé depuis la dernière nouvelle lune (écart possible de plusieurs heures).
- Anecdote : liée à la date du calendrier ; le 29 février reprend celle du 28.
- Conçu pour ~1950–2050.

### Images
Depuis 1.1.2, les 8 PNG sont **fournies dans l'intégration** et servies via `/phase_lune/moon_phases/<slug>.png` (aucune copie). Optionnel : les copier dans `config/www/moon_phases/` pour `/local/moon_phases/`. Noms :

| État `sensor.phase_lune_slug` | `sensor.phase_lune` | Fichier |
|---|---|---|
| `new_moon` | Nouvelle lune | `new_moon.png` |
| `waxing_crescent` | Premier croissant | `waxing_crescent.png` |
| `first_quarter` | Premier quartier | `first_quarter.png` |
| `waxing_gibbous` | Gibbeuse croissante | `waxing_gibbous.png` |
| `full_moon` | Pleine lune | `full_moon.png` |
| `waning_gibbous` | Gibbeuse décroissante | `waning_gibbous.png` |
| `last_quarter` | Dernier quartier | `last_quarter.png` |
| `waning_crescent` | Dernier croissant | `waning_crescent.png` |

> Le dossier `www` nécessite parfois un redémarrage de HA après sa création.

📦 Les 8 images prêtes à copier sont dans [`media/moon_phases/`](https://github.com/XAV59213/phase_lune/blob/main/media/moon_phases/) (incluses dans le zip HACS depuis 1.1.2, servies via `/phase_lune/moon_phases/<slug>.png` — aucune copie). Source/crédit : [papo-o/home-assistant-config](https://github.com/papo-o/home-assistant-config/tree/master/www/moon_phases) · [fil HA Community 86646](https://community.home-assistant.io/t/moon-platform-with-moon-phases-pictures/86646) — licence non précisée par l'auteur, redistribuées avec crédit ([détails](https://github.com/XAV59213/phase_lune/blob/main/media/moon_phases/README.md)).

### Exemple de carte Lovelace (fond sombre)
```yaml
type: markdown
card_mod:
  style: |
    ha-card { background: #0b1020; color: #e8e8f0; text-align: center; }
content: |
  <img src="/phase_lune/moon_phases/{{ states('sensor.phase_lune_slug') }}.png" width="200">

  ## Phase actuelle : {{ states('sensor.phase_lune') }}

  *{{ state_attr('sensor.phase_lune','poetic') }}*

  Illumination : {{ state_attr('sensor.phase_lune','illumination') }} %
```
(`card_mod` est optionnel ; sans lui, utiliser un thème sombre.)

### Calcul
Âge lunaire = jours écoulés depuis une nouvelle lune de référence modulo le mois synodique (29,530588 j). Seuils alignés sur l’intégration Moon du core (échelle 0–28). Illumination ≈ `(1 − cos(2π·âge/29,530588)) / 2 × 100`. Précision : quelques heures.

### Fonctions prises en charge
- 4 capteurs sur un appareil de service « Phase de la Lune » : phase (image, slug anglais, classe `enum` à 8 valeurs traduites), phase en français, illumination (%), anecdote du jour (FR, EN en attribut).
- Attributs : `illumination`, `age_days` (âge équivalent), `poetic`/`poetic_en`, `anecdote`/`anecdote_en`, `day_of_year`, `country`, `hemisphere`, `image_slug`.
- Carte Lovelace `custom:phase-lune-card` et images servies par l'intégration. Pas d'action/service, pas de réseau.

### Mise à jour des données
Calcul local toutes les **15 minutes** (pas d'API). En cas d'erreur inattendue de calcul, les capteurs passent « indisponible » (un message `info` au journal), puis reviennent au calcul suivant (nouveau message).

### Cas d'usage
Afficher la lune du jour sur un tableau de bord ; déclencher un éclairage d'ambiance les nuits de pleine lune ; rappel jardinage/photo à la nouvelle lune ; afficher l'anecdote du jour sur une tablette murale.

### Exemples d'automatisation
```yaml
automation:
  - alias: Pleine lune – notification
    triggers:
      - trigger: state
        entity_id: sensor.phase_de_la_lune_phase_image   # adaptez à votre entity_id
        to: full_moon
    actions:
      - action: notify.notify
        data:
          message: "Pleine lune ce soir 🌕 ({{ state_attr('sensor.phase_de_la_lune_phase_image', 'illumination') }} %)"
  - alias: Nuit sombre – éclairage jardin réduit
    triggers:
      - trigger: numeric_state
        entity_id: sensor.phase_de_la_lune_illumination
        below: 10
    actions:
      - action: light.turn_on
        target: {entity_id: light.jardin}
        data: {brightness_pct: 30}
```

### Dépannage
- **Carte introuvable / ancienne version** : vider le cache du navigateur ou de l'application compagnon, puis recharger.
- **Image absente** : utiliser `image_path: /phase_lune/moon_phases` (servi par l'intégration, aucune copie nécessaire).
- **Image inversée** : vérifier le pays dans *Configurer* (au sud l'image est volontairement miroir).
- **Capteurs « indisponible »** : consulter le journal (`custom_components.phase_lune`) ; ils reviennent au calcul suivant.
- **Phase « décalée » d'un jour par rapport au calendrier** : voir [Précision et limites](#précision-et-limites) (fenêtre ±11–14 h des phases principales).

### Auto-évaluation Quality Scale
Auto-évaluation **volontaire** d'une intégration custom HACS, selon les règles de la [Quality Scale de Home Assistant](https://developers.home-assistant.io/docs/core/integration-quality-scale/) : aucun niveau officiel (bronze, argent…) n'est revendiqué ni attribué. Détail et preuves : [`quality_scale.yaml`](custom_components/phase_lune/quality_scale.yaml).
- 54 règles : **31 faites**, **22 exemptées**, **1 à faire**.
- 308 tests pytest dans un environnement Home Assistant, couverture 100 % (lignes et branches) pour chaque module, contrôle « > 95 % par module » et `mypy --strict` dans le workflow Pytest.
- Reste à faire : icônes via `icons.json` pour le capteur « Phase » en français (ses états libres ne sont pas acceptés comme clés ; les changer casserait automatisations et carte). Les images de marque sont dans `brand/` (affichées à partir de HA 2026.3).

### Documentation
Guides détaillés dans [`docs/`](https://github.com/XAV59213/phase_lune/blob/main/docs/) (et le [wiki](https://github.com/XAV59213/phase_lune/wiki)) : [Accueil](https://github.com/XAV59213/phase_lune/blob/main/docs/Home.fr.md) · [Installation](https://github.com/XAV59213/phase_lune/blob/main/docs/Installation.fr.md) · [Lovelace](https://github.com/XAV59213/phase_lune/blob/main/docs/Lovelace.fr.md) · [FAQ](https://github.com/XAV59213/phase_lune/blob/main/docs/FAQ.fr.md)

### Contribution
Issues et pull requests bienvenues : [ouvrir une issue](https://github.com/XAV59213/phase_lune/issues). Merci de vérifier que les workflows Hassfest et HACS passent.

---

## 🌍 Country / hemisphere (1.2.0)
At setup, pick your **country** (default **France**); change it later via *Configure*. The phase (name, illumination) is the same worldwide; in the **southern hemisphere** the picture is mirrored (waxing ↔ waning look). Attributes: `country`, `hemisphere`, `image_slug` (use `image_slug` for the picture). In France: nothing changes, picture = state.

## 🇬🇧 English

### Description
Home Assistant integration that computes the moon phase, its illumination and a French poetic text **locally** (no API, no dependency).

### Features
- **4 sensors** (phase image, French phase, illumination, fact of the day). Entity ids are generated by Home Assistant from the device name and translated sensor names and can be renamed freely; the ids below are examples only. The card auto-detects the sensors when `entity` is empty:
  - `sensor.phase_lune_slug` → English slug (PNG image name); attributes `illumination`, `age_days`, `phase_fr`, `poetic`
  - `sensor.phase_lune` → French label; attributes `illumination`, `age_days`, `phase_slug`, `poetic`
- **Illumination** in % (0–100) and equivalent lunar age in days
- **Poetic texts** for each phase (French)
- Dynamic `mdi:moon-*` icons, FR/EN translations, one-click UI setup

### Custom Lovelace card (1.1.0)
The `custom:phase-lune-card` card is **loaded automatically** by the integration (no resource to add). Dark hexagon background, large moon picture, current phase, poetic text (4 per phase, daily rotation) and **fact of the day** (365 FR/EN facts, one per day of the year).

Dashboard → Edit → Add card → search “Phase de la Lune”, or YAML:
```yaml
type: custom:phase-lune-card
entity: sensor.phase_lune
image_path: /phase_lune/moon_phases   # PNGs shipped with the integration (no copy)
language: en
```
New attributes: `anecdote`, `anecdote_en`, `day_of_year`, `poetic_en`, `poetics`.

### Installation (HACS)


1. HACS → Integrations → ⋮ → **Custom repositories**
2. Add `https://github.com/XAV59213/phase_lune`, category **Integration**
3. Install **Phase de la Lune**, then restart Home Assistant

Prerequisites: Home Assistant **2024.12** or newer, HACS (or manual install).

Manual install: copy `custom_components/phase_lune` into `config/custom_components/`.

### Configuration
Settings → Devices & services → **Add integration** → "Phase de la Lune". One setting: **Country** (default France), which sets the hemisphere (only the picture is mirrored in the south). Change it later via **Configure** or **Reconfigure** (the integration reloads). Downloadable diagnostics (country, hemisphere, version, calculation status; no personal data). Single instance: a second setup is refused.

### Removal
1. Settings → Devices & services → Phase de la Lune → ⋮ → **Delete** (removes the entry, device and the 4 sensors).
2. Optional: HACS → Phase de la Lune → ⋮ → **Remove**, then restart Home Assistant (the card is no longer loaded; remove `custom:phase-lune-card` cards from your dashboards).

### Accuracy and limitations
- Phase and illumination are computed locally from the true Moon−Sun elongation (Meeus formulas), checked against 249 official USNO instants (≈ 2 min error). Details: [docs/PRECISION.md](https://github.com/XAV59213/phase_lune/blob/main/docs/PRECISION.md).
- Quarters / full / new moon: window of about ±11 to ±14 h around the exact instant (core Moon integration convention).
- `age_days` (kept for compatibility) is since 1.3.2 an **equivalent age** (elongation ÷ 360 × 29.53 d), not the real time since the last new moon (may differ by several hours).
- Fact of the day: tied to the calendar date; Feb 29 reuses Feb 28.
- Designed for ~1950–2050.

### Images
Since 1.1.2, the 8 PNGs **ship with the integration** at `/phase_lune/moon_phases/<slug>.png` (no copy). Optional: copy them to `config/www/moon_phases/` for `/local/moon_phases/`. Names:

| `sensor.phase_lune_slug` state | `sensor.phase_lune` | File |
|---|---|---|
| `new_moon` | Nouvelle lune (New moon) | `new_moon.png` |
| `waxing_crescent` | Premier croissant (Waxing crescent) | `waxing_crescent.png` |
| `first_quarter` | Premier quartier (First quarter) | `first_quarter.png` |
| `waxing_gibbous` | Gibbeuse croissante (Waxing gibbous) | `waxing_gibbous.png` |
| `full_moon` | Pleine lune (Full moon) | `full_moon.png` |
| `waning_gibbous` | Gibbeuse décroissante (Waning gibbous) | `waning_gibbous.png` |
| `last_quarter` | Dernier quartier (Last quarter) | `last_quarter.png` |
| `waning_crescent` | Dernier croissant (Waning crescent) | `waning_crescent.png` |

> The `www` folder may require a HA restart after it is created.

📦 The 8 ready-to-copy images are in [`media/moon_phases/`](https://github.com/XAV59213/phase_lune/blob/main/media/moon_phases/) (included in the HACS zip since 1.1.2, served at `/phase_lune/moon_phases/<slug>.png` — no copy needed). Source/credit: [papo-o/home-assistant-config](https://github.com/papo-o/home-assistant-config/tree/master/www/moon_phases) · [HA Community thread 86646](https://community.home-assistant.io/t/moon-platform-with-moon-phases-pictures/86646) — no license stated by the author, redistributed with credit ([details](https://github.com/XAV59213/phase_lune/blob/main/media/moon_phases/README.md)).

### Lovelace card example (dark)
```yaml
type: markdown
card_mod:
  style: |
    ha-card { background: #0b1020; color: #e8e8f0; text-align: center; }
content: |
  <img src="/phase_lune/moon_phases/{{ states('sensor.phase_lune_slug') }}.png" width="200">

  ## Current phase: {{ states('sensor.phase_lune') }}

  *{{ state_attr('sensor.phase_lune','poetic') }}*

  Illumination: {{ state_attr('sensor.phase_lune','illumination') }} %
```
(`card_mod` is optional; without it, use a dark theme.)

### Calculation
Lunar age = days since a reference new moon modulo the synodic month (29.530588 d). Thresholds match the core Moon integration (0–28 scale). Illumination ≈ `(1 − cos(2π·age/29.530588)) / 2 × 100`. Accuracy: a few hours.

### Supported functions
- 4 sensors on a "Phase de la Lune" service device: phase (picture, English slug, `enum` class with 8 translated values), French phase label, illumination (%), fact of the day (FR, EN as attribute).
- Attributes: `illumination`, `age_days` (equivalent age), `poetic`/`poetic_en`, `anecdote`/`anecdote_en`, `day_of_year`, `country`, `hemisphere`, `image_slug`.
- `custom:phase-lune-card` Lovelace card and pictures served by the integration. No actions/services, no network.

### Data updates
Local computation every **15 minutes** (no API). On an unexpected computation error the sensors become unavailable (one `info` log line), then recover on the next run (another log line).

### Use cases
Show tonight's moon on a dashboard; turn on mood lighting on full-moon nights; gardening/astrophotography reminder at new moon; show the fact of the day on a wall tablet.

### Automation examples
```yaml
automation:
  - alias: Full moon – notification
    triggers:
      - trigger: state
        entity_id: sensor.phase_de_la_lune_phase_image   # adapt to your entity_id
        to: full_moon
    actions:
      - action: notify.notify
        data:
          message: "Full moon tonight 🌕 ({{ state_attr('sensor.phase_de_la_lune_phase_image', 'illumination') }} %)"
  - alias: Dark night – dim garden lights
    triggers:
      - trigger: numeric_state
        entity_id: sensor.phase_de_la_lune_illumination
        below: 10
    actions:
      - action: light.turn_on
        target: {entity_id: light.garden}
        data: {brightness_pct: 30}
```

### Troubleshooting
- **Card not found / old version**: clear the browser or companion app cache, then reload.
- **Missing picture**: use `image_path: /phase_lune/moon_phases` (served by the integration, no copy needed).
- **Mirrored picture**: check the country in *Configure* (southern hemisphere is mirrored on purpose).
- **Sensors unavailable**: check the log (`custom_components.phase_lune`); they recover on the next run.
- **Phase "off by a day" vs a calendar**: see [Accuracy and limitations](#accuracy-and-limitations) (±11–14 h window for principal phases).

### Quality Scale self-assessment
**Voluntary** self-assessment of a custom HACS integration against the [Home Assistant Quality Scale](https://developers.home-assistant.io/docs/core/integration-quality-scale/) rules: no official tier (bronze, silver…) is claimed or awarded. Details and evidence: [`quality_scale.yaml`](custom_components/phase_lune/quality_scale.yaml).
- 54 rules: **31 done**, **22 exempt**, **1 todo**.
- 308 pytest tests in a Home Assistant test environment, 100% line and branch coverage for every module, “> 95% per module” check and `mypy --strict` in the Pytest workflow.
- Still todo: `icons.json` icons for the French “Phase” sensor (its free-text states are not accepted as keys; changing them would break automations and the card). Brand images ship in `brand/` (shown from HA 2026.3).

### Documentation
Detailed guides in [`docs/`](https://github.com/XAV59213/phase_lune/blob/main/docs/Home.md): [Home](https://github.com/XAV59213/phase_lune/blob/main/docs/Home.en.md) · [Installation](https://github.com/XAV59213/phase_lune/blob/main/docs/Installation.en.md) · [Lovelace](https://github.com/XAV59213/phase_lune/blob/main/docs/Lovelace.en.md) · [FAQ](https://github.com/XAV59213/phase_lune/blob/main/docs/FAQ.en.md)

### Contributing
Issues and pull requests welcome: [open an issue](https://github.com/XAV59213/phase_lune/issues). Please make sure the Hassfest and HACS workflows pass.

---

## Licence / License
MIT © 2025-2026 XAV59213
