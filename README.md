# Suivi montagne

Carnet d’entraînement pour la randonnée en montagne (PWA, un seul `index.html`). Les données restent sur l’appareil. La synchro éventuelle passe par un gist secret GitHub : le jeton n’est pas dans le code, ni dans les exports.

## Tests

Depuis la racine du dépôt, avec Chrome :

```bash
npm install --no-save puppeteer-core@25.19.0 axe-core@4.10.3
python3 -m http.server 8767 --bind 127.0.0.1
```

Dans un autre terminal :

```bash
TZ=UTC BASE=http://127.0.0.1:8767 CHROME=/usr/bin/google-chrome REQUIRE_AXE=1 node tests/suite.js
TZ=Europe/Paris BASE=http://127.0.0.1:8767 CHROME=/usr/bin/google-chrome REQUIRE_AXE=1 node tests/suite.js
```

Les captures OCR personnelles ne sont pas dans le dépôt. Aucun test n’appelle `api.github.com`.

Le mode Terrain (v41) garde la dernière trace GPX importée dans l’onglet Trace sous la clé `suiviMontagne.v1.terrain` (localStorage). Cette clé n’entre pas dans l’export JSON, les copies de sécurité ni le gist. La v44.2 ajoute `suiviMontagne.v1.rec` (enregistrement en cours, même exclusion) et sous-échantillonne les traces longues par Douglas-Peucker (premier point, dernier point et point le plus haut toujours gardés, plafond 800). Le D+ et le D− d’une trace GPS sont lissés (médiane sur 5 points, hystérésis de 8 m). Le jeton reste dans `suiviMontagne.v1.sync`. Les traces déjà attachées à un sommet suivent le stockage GPX existant (IndexedDB).

La v42 ajoute trois autres clés locales, elles aussi hors export et hors gist : `suiviMontagne.v1.feu` (météo des feux), `suiviMontagne.v1.sac` (cases de la checklist) et `suiviMontagne.v1.proche` (nom et numéro du contact). Aucune n’est dans le code en dur.

Feux de la liste d’objectifs (seulement si une date prévue est posée et dans les 16 jours, sinon pastille neutre ; « Fait » si le sommet est gravi) :

- déconseillé (rouge) : orage (code ≥ 95), vent ≥ 70 km/h, ou le jour même il est déjà trop tard pour partir (l’heure actuelle dépasse le départ au plus tard) ;
- vigilance (orange) : vent ≥ 40 km/h, rafales ≥ 60 km/h, température ≤ 0 °C, ou isotherme 0 °C sous l’altitude du sommet ;
- favorable (vert) : aucune de ces conditions.

Les heures de départ au plus tard, de demi-tour et de retour viennent d’une seule fonction, `planHoraire` (v42.1). La marge est partout de **20 minutes avant le coucher** calculé au départ de l’objectif (NOAA, comme le mode Terrain) :

- retour = coucher − 20 min ;
- demi-tour = coucher − 40 % de la durée aller-retour − 20 min (`terrainTurnaround`, v44.1 : la montée compte pour 60 % du temps, boucles comprises) ;
- départ au plus tard = coucher − durée aller-retour − 20 min.

La durée est celle de l’objectif (`h`, ou `hJ` pour une itinérance). Si le départ est déjà passé, ou si la sortie ne tient pas avant le coucher, l’écran affiche « Trop tard pour partir aujourd’hui » et ne propose pas d’horaire après le coucher. Le mode Terrain sans sommet visé utilise le GPS ; dès qu’un sommet est visé, c’est le départ de ce sommet, comme les autres écrans.

L’appel Open-Meteo (déjà autorisé) part seulement quand l’accueil ou l’onglet Objectifs est affiché. Hors ligne, la dernière copie datée reste affichée, sans nouvel appel.

La v43 ouvre sur l’accueil « Aujourd’hui » (prochain objectif, horaires `planHoraire`, séance du jour, forme de la semaine, raccourcis). La barre a cinq entrées : Accueil, Journal, Objectifs, Progrès, Plus. Préparation, Équipement, Poids, Données et le mode Terrain restent accessibles depuis Plus. L’onglet mémorisé est dans `suiviMontagne.v1.nav` ; une valeur qui n’est plus un onglet ramène à l’accueil. `renderAll` appelle `renderHome()` en plus des rendus déjà là.

La date « aujourd’hui » suit le fuseau du téléphone. Les heures de soleil, de météo et de synchro affichées sont celles de Paris. La CI relance donc la suite en UTC et en Europe/Paris.
