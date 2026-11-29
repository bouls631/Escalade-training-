# 🧗 Escalade Pro Training

Application web (PWA) d'entraînement escalade : **niveau réglable de 5b à 8a**, plan jour par jour et suivi de progression sur 12 semaines.

Programme pensé pour **la voie max le mardi, le volume le jeudi**, le blocage allégé le lundi, les doigts et la 1RM le vendredi, l'endurance des doigts le dimanche et un repos complet le mercredi.

## Fonctionnalités

- ◎ **Aujourd'hui** — la séance du jour, son brief de coach, la checklist à cocher, le bouton de validation, et le chrono de la séance quand il y en a un : blocage/gainage le lundi, voie max mardi, volume jeudi, doigts et 1RM le vendredi (avec le poids utilisé, la prescription et tes records par prise), endurance des doigts le dimanche. Tout est sur cette page, pas d'onglet Force
- 🗓️ **Semaine** — 7 jours : lundi blocage et gainage allégés, **mardi voie max (salle)**, mercredi repos complet, **jeudi volume (salle)**, vendredi doigts + 1RM, samedi endurance et mobilité, dimanche endurance des doigts (J3)
- 📆 **Semaine calculée** — elle avance toute seule depuis la date de lancement du cycle (décharges S4/S8/S12 comprises), avec un ajustement manuel ± si tu as manqué des semaines
- 🎯 **Niveau réglable** — un curseur qui pilote tout : cotations, volume de voies, essais par voie, prise du fingerboard, lest, séries de la séance maison
- 🧠 **Coach** — avis calculé sur tes voies à la cotation cible (au moins 5 voies, 3 jours différents, moins de 3 semaines) : il propose de monter ou de descendre d'un cran, avec un bouton « Appliquer »
- 📉 **Profil faible** — taux de flash par profil (dévers, dalle, verticale, toit) calculé depuis le journal ; le profil le plus faible devient la priorité du jeudi
- 🖐️ **Chrono doigts** — mise en place 10 s, travail, repos, enchaînés automatiquement sur toutes les séries ; le poids réellement utilisé est noté et ton record par prise s'affiche
- 🏠 **Chrono maison** — séquence scriptée du lundi (blocage 1 bras, front lever, dips aux anneaux) et du dimanche (cluster, 7"/3", 3"/3") : le chrono attend ta validation sur chaque série puis décompte le repos (2:00 au blocage, 1:30 au front lever, 10 min le dimanche) avant de passer à l'exercice suivant. Aucune barre, aucune chaise
- ⏱️ **Chrono à la demande** — n'importe quelle durée écrite dans le programme (`20 min`, `Repos 5 min`, `7s`) est cliquable : elle ouvre le chrono flottant, déjà chargé, que tu ajustes au pas de 30 s / 10 s / 5 s avant de le lancer
- 🎓 **Fin de cycle** — à la 12e semaine, bilan du cycle et nouveau palier en un clic
- ▲ **Mur** — journal de voies (cotation, profil, flash/work/chute, note) et note de séance
- ◔ **Bilan** — progression, taux de flash sur la cotation cible, taux par profil, voies du cycle, historique, alertes santé des doigts
- 📱 **PWA** — installable sur téléphone, fonctionne hors-ligne (service worker)
- 💾 Données stockées dans `localStorage` (aucun serveur requis)

## Vérification

```
node test_plan.js
```

## Mise en route

Ouvrir `index.html` dans un navigateur, ou déployer sur [GitHub Pages](https://pages.github.com/) :

1. Aller dans **Settings → Pages** du dépôt GitHub
2. Source : `Deploy from a branch` → branche `main` / dossier `/ (root)`
3. L'app est disponible à l'URL `https://<user>.github.io/Escalade-training-/`

## Structure

```
├── index.html           # App complète (une seule page)
├── test_plan.js         # Contrôle du moteur de niveau, des chronos et du coach (node)
├── manifest.webmanifest # Manifest PWA (installation)
├── sw.js                # Service worker (offline / cache)
├── icons/               # Icônes PWA (180, 192, 512)
├── .nojekyll            # Désactive Jekyll sur GitHub Pages
└── github.txt           # URL du dépôt distant
```