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

La date « aujourd’hui » suit le fuseau du téléphone. Les heures de soleil, de météo et de synchro affichées sont celles de Paris. La CI relance donc la suite en UTC et en Europe/Paris.
