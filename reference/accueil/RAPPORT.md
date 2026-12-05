# Maquettes — Lot 2 : accueil « Aujourd’hui » et navigation

Rien n’a été modifié dans le dépôt, rien n’a été poussé ni publié. Les fichiers sont uniquement dans `/workspace/maquettes-accueil/`.

Format : téléphone 407×874 CSS, rendu Chrome headless à DPR 3 (PNG 1221×2622). Les vues 320 px font 960×2622. Style calqué sur l’appli v42.1 (crête SVG, pastille Synchro, Outfit, cartes, boutons soleil, feux, libellés de nav à 11–12 px, cibles ≥ 44 px).

Sources lues, sans écriture : `origin/main` ad25ce0 (v42.1, `git show`, aucun checkout), audit `/workspace/audit-interface/Audit-interface-Suivi-montagne-v42.0.pdf`, maquettes `/workspace/maquettes-nouveautes/base.css`, sauvegarde `/workspace/backup-out/suivi-montagne-20261128-092953.json` (DATA_VERSION = 4).

L’audit place bien la **liste Objectifs compacte (N4)** dans le lot 2, ainsi que la date fixée depuis l’accueil (N9). Les deux ont donc été maquettés. Les autres tickets du même lot (F1 saisie selon le type, F2 dialogues maison, C2 checklist unique locale, A7 liste de séances compacte) n’ont pas de maquette d’écran dédiée : A7 apparaît déjà dans les lignes de séances de l’accueil A.

---

## Liste des PNG

- `/workspace/maquettes-accueil/Vue-ensemble.png` — Planche des dix écrans, pour comparer d’un coup les variantes d’accueil, de navigation, de Plus et d’Objectifs.
- `/workspace/maquettes-accueil/Accueil-A.png` — Tableau de bord en cartes : prochain objectif, feu, horaires, séance du jour, forme de la semaine, raccourcis et trois dernières séances.
- `/workspace/maquettes-accueil/Accueil-B.png` — Même contenu en fil chronologique : d’abord aujourd’hui (écart, séance, forme), puis la sortie du 12/12, puis un résumé du journal.
- `/workspace/maquettes-accueil/Accueil-C.png` — Version minimaliste centrée sur la prochaine sortie, avec une grande photo, les horaires, puis le reste en second.
- `/workspace/maquettes-accueil/Nav-A.png` — Barre classique à 5 entrées (Accueil · Journal · Objectifs · Progrès · Plus), icônes + libellés 12 px, cibles 44 px ; même contenu que l’accueil A.
- `/workspace/maquettes-accueil/Nav-B.png` — Même barre, avec un bouton + central surélevé qui ouvre le menu Séance / Import / Pesée / Partir.
- `/workspace/maquettes-accueil/Nav-A-320.png` — Rendu à 320 px de la barre classique : les cinq libellés restent entiers à 11 px.
- `/workspace/maquettes-accueil/Nav-B-320.png` — Même largeur de 320 px pour la variante au bouton central.
- `/workspace/maquettes-accueil/Plus.png` — Écran Plus, où atterrissent Prépa, Équipement, Poids, Données, Réglages, l’import et le raccourci Terrain.
- `/workspace/maquettes-accueil/Objectifs-A.png` — Liste compacte en cartes d’environ 140 px : La Rhune épinglée en tête, puis à préparer, les faits repliés.
- `/workspace/maquettes-accueil/Objectifs-B.png` — Même liste en lignes plus denses, pour voir davantage de sommets d’un coup.
- `/workspace/maquettes-accueil/Fixer-date.png` — Feuille « Date prévue » ouverte depuis l’accueil (N9), sans passer par la liste Objectifs.

Les HTML sources et `base.css` sont à côté, pour retoucher une maquette sans repasser par l’appli. Les photos des sommets, déjà dans l’appli (Wikimedia Commons), sont copiées dans `/workspace/maquettes-accueil/img/`.

---

## Données réelles vs données d’exemple

**Viennent de la sauvegarde du 28/11/2026 et du catalogue v42.1**

- Prochain objectif selon `nextObjective()` / `OBJ_BY_DIFF` : **La Rhune** (n° 4), statut « À préparer », sans date prévue. Préparation 38 %, plan complet 5/5 (p0 et p1 matching automatique sur les journées des 6 et 7/11, p2–p4 cochés dans la sauvegarde). D+ 740 m, 9,8 km, 4 h, départ au col de Saint-Ignace, sommet 905 m.
- Autres objectifs de la sauvegarde : Puy de Dôme Muletiers fait le 6/11, Chèvres fait le 7/11, Puy de Sancy à préparer sans date, Puy de la Vache fait le 16/12/2025. Les autres sommets du catalogue restent « à préparer » par défaut.
- Séance du jour : entretien (plan complet), comme sur la carte « Ta prochaine étape » de l’appli actuelle.
- Forme : 0 séance et 0 m de D+ sur la semaine 49 (1–6/12). Dernière séance le 9/11/2026, soit **27 jours** d’écart au 6/12/2026 (dimanche, date du jour).
- Dernières séances, chiffres de la sauvegarde : 9/11 marche 5,2 km, D+ 28 m, 54 min, 118 bpm ; journée du 7/11 au sentier des Chèvres (3 traces, 11,12 km, D+ 776 m, 3 h 38) ; journée du 6/11 aux Muletiers (4 traces, 11,6 km, D+ 628 m, 3 h 35).
- Horaires du 12/12 pour La Rhune, calculés avec `planHoraire()` v42.1 (marge unique 20 min, durée A/R 4 h) : lever 08:29, coucher 17:31, départ au plus tard **13h11**, demi-tour **15h23**, retour **17h11**. Les coordonnées du départ n’apparaissent nulle part à l’écran.

**Données d’exemple (clairement marquées « ex. » / « exemple »)**

- Date prévue de La Rhune : **samedi 12 décembre 2026**. Dans la sauvegarde, cette date n’existe pas (d’où la feuille N9).
- Météo et feu orange : 5 °C, vent 45 km/h, rafales 62 km/h, pas d’orage, isotherme 0 °C à 1 200 m (au-dessus du sommet). Inventée, aucun appel réseau. Le feu est orange à cause du vent et des rafales (seuils v42 : vent ≥ 40 km/h ou rafales ≥ 60 km/h).

---

## Correspondance des anciens onglets

| Aujourd’hui (v42.1) | Lot 2 proposé |
|---|---|
| *(n’existe pas : la carte « Ta prochaine étape » est dans le Journal)* | **Accueil** « Aujourd’hui », premier onglet |
| Journal | **Journal** (séances, import, calendrier — sans la carte prochaine étape en double, N5) |
| Objectifs | **Objectifs** (liste compacte, N4) |
| Prépa | **Plus → Préparation** |
| Évolution | **Progrès** (renommé, reste dans la barre) |
| Terrain | Plus dans la barre. On y entre par **Partir** depuis l’accueil ou la fiche, et par une ligne dans Plus. La fusion Jour J + Terrain (« Mode Sortie ») reste le **lot 3**. |
| Données | **Plus → Données et synchro** |
| Équipement (sous-onglet de Prépa) | **Plus → Équipement** |
| Poids (sous-onglet d’Évolution) | **Plus → Poids** |
| Bouton + flottant (souvent sur le mauvais écran, N6) | Raccourcis sur Accueil / Journal, ou **bouton + central** (Nav B) : Séance, Import Mi Fitness, Pesée, Partir |
| « Fixer la date » qui envoie vers la 4e carte Objectifs (N9) | Feuille « Date prévue » depuis l’accueil, on reste sur place |

---

## Remarques techniques (zone rouge, changements additifs)

Rappel zone rouge : stockage du jeton, format data/gist, DATA_VERSION = 4, `numify()`, fusion du plan, critère p0, musculation hors critère C, fichier unique, préfixes de cache et `img-v1`, historique d’analyse, migration v29, architecture `renderAll`, CSP, `esc()` / `toast()` / `safeUrl()`.

**Ce qui toucherait la zone rouge, et comment le faire de façon additive**

- **Nouvel écran Accueil dans `renderAll`** — l’audit le classe « à la marge ». Aujourd’hui : `renderAll()` appelle déjà `renderJournal()`, `renderObj()`, `renderPrep()`, `renderEvo()`, `renderPoids()`, `renderEquip()`, plus `renderSummit` si une fiche est ouverte, `DAYV.rerender()` si Jour J est ouvert, et `TERRAIN.paint()` si le mode Terrain est ouvert (sans relancer les capteurs). La voie additive : ajouter `renderHome()` (ou `renderAccueil()`) dans cette liste, **sans changer l’ordre ni le contrat** des autres appels, et surtout sans toucher à `TERRAIN.paint()`. Nouvel identifiant de page, par exemple `home`, à ajouter à `TABS` (aujourd’hui `['journal','obj','prep','evo','terrain','data']`) et à `show()`. Point d’entrée par défaut : `show('home')` à la place de `show('journal')` au démarrage. `DATA_VERSION` reste à 4 : l’accueil ne fait que lire séances, objectifs, plan et `planHoraire()`.

- **Historique / retour** — Jour J s’appuie déjà sur l’historique. En lot 2, on n’y touche pas. Pour l’accueil : si une fiche s’ouvre depuis Accueil, il suffit d’un `sumFrom = 'home'` du même genre que depuis le Journal, avec un bouton retour explicite (N7, plutôt lot 3 pour le titre de fiche). Pas de nouveau schéma d’historique.

- **`TERRAIN.paint()` et rechargement SW différé** — à ne pas modifier en lot 2. Le bouton « Partir » ouvre le mode Terrain existant. Tant que le mode est ouvert, le service worker continue de reporter le rechargement, comme aujourd’hui. La fusion Jour J + Terrain (N2) est reportée au lot 3, précisément parce qu’elle touche à ce contrat.

- **DATA_VERSION 4 et format gist** — inchangés. La date prévue existe déjà sur `DB.objectifs[n].datePrevue`. Les feux météo et le cache météo restent locaux (déjà le cas). La checklist (C2, si on la traite dans la même PR) doit rester sur l’appareil, hors export et hors gist, comme les traces Terrain. Aucun nouveau champ synchronisé n’est nécessaire pour Accueil, la barre à 5, Plus ou la liste compacte. Les déplacements d’Équipement, Données, Prépa et Poids sont du routage d’interface, pas un changement de données.

- **Ce qui est hors zone rouge** : `show()` / `TABS`, `renderObj()` pour les cartes compactes, la feuille de date (N9), le menu du bouton +, l’écran Plus. Les libellés nouveaux passent par `esc()` ou `textContent`.

**Périmètre conseillé pour la PR Cursor (1 ou 2 PR, comme l’audit)**

1. Accueil + barre Accueil · Journal · Objectifs · Progrès · Plus (avec le + contextuel, pas de Terrain dans la barre).
2. Liste Objectifs compacte et feuille « Fixer la date » depuis l’accueil.
3. Optionnel dans la même vague, s’il reste du temps : lignes de séances compactes (A7). F1, F2 et C2 peuvent suivre juste après, toujours sans monter `DATA_VERSION`.

Rien n’est à coder tant que les variantes n’ont pas été choisies (Accueil A/B/C, Nav A/B, Objectifs A/B) et que le feu vert n’a pas été donné.
