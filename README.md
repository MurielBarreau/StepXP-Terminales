# StepXP — Savoir S'entraîner Physiquement (Terminales)

Application web (PWA) pour les élèves de terminale : zones de fréquence cardiaque (Karvonen), orbes, modes **Chill / Combo / Turbo**, chrono des séries, carnet d'entraînement, projet de transformation, XP et talents.

- Fonctionne hors connexion une fois installée (service worker).
- Aucune donnée collectée : tout reste sur l'appareil de l'élève (stockage local, préfixe `stepxpt`).

## Les 3 modes de série

| Mode | Zone | Nature de l'effort | Exemple de série |
|---|---|---|---|
| CHILL | Zone 2 | Modéré et prolongé | 2×18' R=4' |
| COMBO | Zone 3 | Long et soutenu | 4×6' R=2'30 |
| TURBO | Zones 4 / 5 | Bref et intense | 3×(8×30''/30'') R=4' |

## Mise en ligne sur GitHub Pages

1. Déposer **tous** les fichiers de ce dossier à la racine d'un dépôt (ou d'un sous-dossier dédié).
2. *Settings → Pages → Deploy from a branch → main / (root)*.
3. L'application est ensuite disponible à `https://<compte>.github.io/<depot>/`.

Tous les chemins sont relatifs et le cache hors ligne porte le nom `stepxpt-…` : l'appli ne gêne pas les autres applis hébergées sur le même compte.
Mise à jour automatique : après avoir remplacé index.html dans le dépôt, les téléphones des élèves récupèrent la nouvelle version à la prochaine ouverture (affichage instantané depuis le cache, puis rechargement automatique dès que le chrono est arrêté). Il n'est plus nécessaire de modifier sw.js.

## Licence

© Muriel Barreau, CEDREPS, 2026 — [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.fr) : réutilisation libre avec attribution, sans usage commercial.

Le numéro de version s'affiche en bas de l'appli (« Version AAAA-MM-JJ.n ») : il permet de vérifier qu'un téléphone a bien reçu la dernière mise à jour. L'appli revérifie index.html à l'ouverture, au retour sur l'appli et toutes les 15 minutes.

## Si une mise à jour n'arrive pas chez un élève

1. Vérifier le numéro de version en bas de l'appli et le comparer à celui d'une fenêtre de navigation privée ouverte sur l'adresse de l'appli (si la fenêtre privée affiche une ancienne version, le problème vient du dépôt GitHub, pas du téléphone).
2. Sur la nouvelle version : toucher « Forcer la mise à jour » en bas de l'appli (les données de l'élève sont conservées).
3. Élève bloqué sur une ancienne version sans ce lien : ouvrir `https://<compte>.github.io/<depot>/maj.html` dans le navigateur. Cette page supprime le cache et le service worker de cette appli uniquement, puis recharge la dernière version. Elle ne touche ni au carnet ni aux XP, ni aux autres applis du même compte GitHub.

## Pouvoirs débloqués (badges)

À 150 XP dans une orbe, l'élève débloque le pouvoir correspondant : Maîtrise du flow énergétique, Expertise technique, Pilotage des paramètres, Intelligence sensorielle, Pouvoir de coopération. Les 5 images sont dans le dossier `badges/` (flow, tech, strat, ress, coop au format .webp) : ce dossier doit être déposé dans le dépôt avec les autres fichiers.

