# Mon Humeur

**[Français](#français) · [English](#english)**

---

## Français

Journal d'humeur, de sommeil et de traitement, en une seule page web. L'app est installable sur téléphone et fonctionne hors-ligne.
**Toutes les données restent sur l'appareil** : aucun compte, aucun serveur, aucune collecte.

> ⚠️ **Avertissement** — Mon Humeur est un outil de suivi personnel. Ce n'est pas un dispositif médical : l'app ne pose aucun diagnostic et ne remplace pas l'avis d'un professionnel de santé. Ne modifie jamais un traitement sans en parler à ton médecin.
> En cas de détresse : 143 (Suisse) · 3114 (France) · 0800 32 123 (Belgique) · 988 (Canada) · [findahelpline.com](https://findahelpline.com) · urgence 112.

### Fonctionnalités
- **Saisie quotidienne** : humeur matin, midi, soir et qualité du sommeil, sur une échelle de 1 (au top) à 10 (au plus difficile), avec un commentaire pour chaque moment.
- **Symptômes et repères** : cases à cocher modifiables, que l'app peut pré-cocher à partir des commentaires.
- **Traitement** : chaque changement de dose ou arrêt est noté. Une chronologie montre les doses sous la courbe d'humeur. L'app peut aussi repérer les changements dans les commentaires, et rien n'est ajouté sans validation.
- **Poids** : courbe, variations et superposition de l'humeur.
- **Statistiques** : tendances, moments de la journée, jours de la semaine, météo, travail et congé, symptômes.
- **Calendrier et recherche** dans les commentaires.
- **Rapport PDF** complet, avec des options pour exclure les commentaires, les symptômes, etc.
- **Exports** JSON (sauvegarde complète) et CSV, plus l'import.
- Interface en **français ou anglais** (automatique selon le téléphone), thème clair ou sombre.

### Installation
Ouvre l'adresse GitHub Pages du projet dans Chrome, puis menu ⋮ → **Installer l'application**.

### Confidentialité
- Les données sont enregistrées dans le stockage local du navigateur. Elles ne quittent jamais l'appareil et ne sont pas chiffrées.
- Seule exception : la météo, si tu choisis une ville. Les coordonnées de la ville et une plage de dates sont alors envoyées à [Open-Meteo](https://open-meteo.com) (données © Open-Meteo, CC BY 4.0).
- **Exporte régulièrement ta sauvegarde JSON** et garde-la en lieu sûr : elle contient des données de santé. Ne la mets jamais dans ce dépôt.

---

## English

Mood, sleep and treatment journal in a single web page. The app can be installed on a phone and works offline.
**All data stays on the device**: no account, no server, no tracking.

> ⚠️ **Disclaimer** — Mon Humeur is a personal tracking tool. It is not a medical device: it does not diagnose anything and does not replace advice from a health professional. Never change a treatment without talking to your doctor.
> If you are struggling: 988 (US/Canada) · 116 123 (UK/Ireland) · 143 (Switzerland) · [findahelpline.com](https://findahelpline.com) · emergency 112 / 911.

### Features
- **Daily log**: morning, midday and evening mood plus sleep quality, on a scale from 1 (great) to 10 (hardest), with a comment for each.
- **Symptoms & markers**: editable checkboxes, which the app can pre-tick from your comments.
- **Treatment**: dose changes and stops, with a timeline of doses under the mood curve. The app can also find changes in your comments, and nothing is added without your approval.
- **Weight**: chart, changes and mood overlay.
- **Stats**: trends, time of day, day of week, weather, work vs days off, symptoms.
- **Calendar and search** across comments.
- **PDF report** with options to leave out comments, symptoms, etc.
- **JSON** (full backup) and **CSV** export, plus import.
- **French or English** interface (follows the phone language automatically), light or dark theme.

### Install
Open the project's GitHub Pages address in Chrome, then menu ⋮ → **Install app**.

### Privacy
- Data is stored in the browser's local storage. It never leaves the device and is not encrypted.
- Only exception: weather, if you pick a city. The city's coordinates and a date range are then sent to [Open-Meteo](https://open-meteo.com) (data © Open-Meteo, CC BY 4.0).
- **Export your JSON backup regularly** and keep it somewhere safe: it contains health data. Never commit it to this repository.

---

## Structure

| Fichier / File | Rôle / Purpose |
|---|---|
| `index.html` | L'application complète, sans dépendance · The whole app, no dependencies |
| `sw.js` | Service worker (hors-ligne / offline) |
| `manifest.webmanifest` | Installation |
| `icons/` | Icônes · Icons |

Après une mise à jour de `index.html`, change le nom du cache dans `sw.js` (`mon-humeur-v5` → `v6`). · After updating `index.html`, bump the cache name in `sw.js`.

## Licence / License

[Apache 2.0](LICENSE) · voir / see [NOTICE](NOTICE).
