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

Le mode Terrain (v41) garde la dernière trace GPX importée dans l’onglet Trace sous la clé `suiviMontagne.v1.terrain` (localStorage). Cette clé n’entre pas dans l’export JSON, les copies de sécurité ni le gist. Le jeton reste dans `suiviMontagne.v1.sync`. Les traces déjà attachées à un sommet suivent le stockage GPX existant (IndexedDB).

La v42 ajoute trois autres clés locales, elles aussi hors export et hors gist : `suiviMontagne.v1.feu` (météo des feux), `suiviMontagne.v1.sac` (cases de la checklist) et `suiviMontagne.v1.proche` (nom et numéro du contact). Aucune n’est dans le code en dur.

Feux de la liste d’objectifs (seulement si une date prévue est posée et dans les 16 jours, sinon pastille neutre ; « Fait » si le sommet est gravi) :

- rouge : orage (code ≥ 95), vent ≥ 70 km/h, ou l’heure actuelle dépasse le demi-tour le jour même ;
- orange : vent ≥ 40 km/h, rafales ≥ 60 km/h, température ≤ 0 °C, ou isotherme 0 °C sous l’altitude du sommet ;
- vert : aucune de ces conditions.

L’appel Open-Meteo (déjà autorisé) part seulement quand l’onglet Objectifs est affiché. Hors ligne, la dernière copie datée reste affichée, sans nouvel appel.

La date « aujourd’hui » suit le fuseau du téléphone. Les heures de soleil, de météo et de synchro affichées sont celles de Paris. La CI relance donc la suite en UTC et en Europe/Paris.
