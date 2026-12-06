# Maquettes — Lot 3 : fiche sommet découpée + Mode Sortie

Rien dans le dépôt, rien poussé, rien publié. Tout est dans `/workspace/maquettes-sortie/` (PNG + HTML + `sortie.css` + générateurs `gen_*.py`).
Format : 407×874 CSS, DPR 3 (1221×2622), Chrome headless. Fiche 320 px : 960×2622. R2 : 1280×800 DPR 2.
Sources : `origin/main` f7e5b1b (v43.0, `git show`, aucun fichier du dépôt touché), audit v42.0 (PDF + captures), sauvegarde du 28/11 (lecture seule), et l'appli v43.0 elle-même rendue en local avec ta sauvegarde pour lire les vraies sections, hauteurs, textes et horaires.

## PNG (chemin absolu + une phrase)
**Planche**
- `/workspace/maquettes-sortie/Vue-ensemble.png` — les 22 écrans en 4 bandes (fiche A, fiche B + autres, Mode Sortie A, Mode Sortie B).

**Fiche sommet — A : onglets internes (Aperçu · Itinéraire · Prépa · Sortie · Infos)**
- `/workspace/maquettes-sortie/Fiche-A-Apercu.png` — en-tête avec le nom du sommet (N7), photo réduite, 4 pastilles (D+, km, durée, difficulté 4/13), bandeau feu + horaires, onglets, puis l'Aperçu (Partir, Sécurité résumée, Mon ascension).
- `/workspace/maquettes-sortie/Fiche-A-Itineraire.png` — onglet Itinéraire, en-tête réduit au défilement : carte, étapes, départ/accès.
- `/workspace/maquettes-sortie/Fiche-A-Prepa.png` — onglet Prépa : anneau 38 %, critères A–D, plan 5/5, conseils repliés, matériel « possédé ».
- `/workspace/maquettes-sortie/Fiche-A-Sortie.png` — onglet Sortie : horaires, météo au sommet, trace GPX, Partir.
- `/workspace/maquettes-sortie/Fiche-A-Infos.png` — onglet Infos : saison, dangers, technique/eau, bons plans, à vérifier, sources.
- `/workspace/maquettes-sortie/Fiche-A-320.png` — même Aperçu à 320 px : le titre « La Rhune » n'est plus tronqué (N7), 5 onglets lisibles.

**Fiche sommet — B : sections repliables avec résumé**
- `/workspace/maquettes-sortie/Fiche-B-Replie.png` — 8 sections fermées, chacune avec une ligne de résumé, et un bouton Partir collant.
- `/workspace/maquettes-sortie/Fiche-B-Ouvert.png` — la section Préparation ouverte (état défilé), les autres restent en résumé.

**Autres écrans du lot 3**
- `/workspace/maquettes-sortie/Fiche-Sections.png` — les 20 sections réelles avec leur hauteur en px et leur nouvel onglet.
- `/workspace/maquettes-sortie/Fiche-2colonnes-1280.png` — R2 : fiche en 2 colonnes à 1280 px (infos | carte + météo + Partir).
- `/workspace/maquettes-sortie/Harmonisation.png` — A5/A6 : 6 tailles, 3 rayons, 8 couleurs, 24 icônes SVG au trait.

**Mode Sortie — A : parcours Avant → En marche → Retour**
- `/workspace/maquettes-sortie/Sortie-A1-Avant.png` — départ au plus tard, météo, check-list de sac, Prévenir un proche, « Partir », SOS en haut.
- `/workspace/maquettes-sortie/Sortie-A1-TropTard.png` — état « Trop tard pour partir aujourd'hui » : carte rouge, horaires grisés, pas de bouton Partir, « Choisir une autre date ».
- `/workspace/maquettes-sortie/Sortie-A2-EnMarche.png` — en enregistrement : compte à rebours du demi-tour, ±15 min, trace en cours, tuiles AR/Soleil/Position/Stroboscope, Sommet atteint / Terminer.
- `/workspace/maquettes-sortie/Sortie-A3-Retour.png` — fin : feuille « Créer la séance » préremplie par la trace, case « gravi ».
- `/workspace/maquettes-sortie/Sortie-A4-SOS.png` — SOS ouvert en un tap depuis la pastille rouge : 112, SMS 114, stroboscope, position (masquée), soleil.
- `/workspace/maquettes-sortie/Sortie-PleinSoleil.png` — R3 : thème « Plein soleil » (fond clair, contours noirs) sur l'écran En marche.

**Mode Sortie — B : écran unique + sous-onglets (Sortie · Trace · AR · Soleil · SOS)**
- `/workspace/maquettes-sortie/Sortie-B1-Avant.png` — onglet Sortie avant le départ (mêmes blocs que A1).
- `/workspace/maquettes-sortie/Sortie-B1-TropTard.png` — « Trop tard » dans l'onglet Sortie.
- `/workspace/maquettes-sortie/Sortie-B2-Trace.png` — onglet Trace en enregistrement : mini-carte, distance/D+/points, Importer GPX, Arrêter.
- `/workspace/maquettes-sortie/Sortie-B3-AR.png` — onglet AR : viseur, focales 15/23/50 mm, cap.
- `/workspace/maquettes-sortie/Sortie-B4-SOS.png` — onglet SOS plein écran, en rouge.
- `/workspace/maquettes-sortie/Sortie-B5-Soleil.png` — onglet Soleil : lever/coucher/durée, plan horaire, jour restant.

SOS reste à un tap partout : pastille rouge 48 px dans la barre du haut (A et B), plus l'onglet SOS en B.
Non maquetté : l'onglet Sortie de B « en marche » (il reprend les blocs de A2) ; les sous-écrans AR/Soleil de A (ce sont les panneaux B3/B5 ouverts depuis les tuiles).

## Réel vs exemple (les exemples portent le badge « EX. »)
**Réel** — La Rhune n° 4/13, 905 m, départ 169 m, D+ ≈ 740 m, 9,8 km, 4 h A/R, difficulté 4/13 Modéré, crédit photo, textes d'itinéraire/accès/dangers/saison/sources, fermeture du petit train (info), préparation 38 % (A 6, B 1, C 38, D 8 %), plan 5/5, matériel 8/10 possédés (lunettes et carte à acheter), modèle de sac Hiver (14 articles, 4 non achetés), vérifié le 27/11. Horaires du 12/12 avec la marge de 20 min : lever 08:29, coucher 17:31, crépuscule 18:04, durée du jour 9 h 02, départ 13h11, demi-tour 15h23, retour 17h11. Le cas « Trop tard » est réel aujourd'hui : sans date prévue, il est plus de 13h11.
**Exemple** — date du 12/12 (absente de la sauvegarde), météo et feu orange, heure 14h12/14h17, enregistrement (3,4 km, 310 m, 86 points, 01:12:07), bilan de fin (9,6 km, 735 m, 3 h 52), cases du sac cochées, contact « Marie », cap 312°, précision GPS. La position est masquée (« 43,3••••• »), aucune coordonnée précise, aucun jeton.

## Où va chacune des 20 sections de la fiche (La Rhune : 8 834 px de cartes, 9 424 px de page)
| # | Section actuelle | px | Fiche A (onglet) | Fiche B (section repliable) |
|---|---|---|---|---|
| 1 | En-tête : photo, 6 tuiles, difficulté, note, légende ⚠︎ | 754 | En-tête fixe : photo réduite + 4 pastilles + bandeau feu/horaires ; note ⛔ → bandeau de l'Aperçu ; légende ⚠︎ → pied d'Infos | idem (en-tête) |
| 2 | Sécurité | 577 | Aperçu (repli + 1er risque + « vérifié ») ; saison/risques détaillés → Infos | Sécurité |
| 3 | Sur le terrain (lever/coucher, horaires, profil, boutons) | 391 | Sortie (horaires, soleil) ; profil de trace → Itinéraire ; boutons → Partir | Sortie |
| 4 | Plan pour ce sommet | 543 | Prépa | Préparation |
| 5 | Mon ascension | 258 | Aperçu (une ligne qui ouvre l'analyse) | Préparation |
| 6 | Jour J | 750 | Supprimée : devient le bouton « Partir » (Aperçu, Sortie, barre collante) | bouton Partir collant |
| 7 | Carte | 654 | Itinéraire | Itinéraire et carte |
| 8 | Météo au sommet | 476 | Sortie | Sortie |
| 9 | Départ, parking et accès | 323 | Itinéraire | Départ, parking, accès |
| 10 | Itinéraire | 270 | Itinéraire | Itinéraire et carte |
| 11 | Variantes | 110 | Itinéraire | Itinéraire et carte |
| 12 | Technique, carte et secours | 202 | Infos | Infos pratiques et sources |
| 13 | Eau et refuges | 153 | Infos | Infos pratiques et sources |
| 14 | Meilleure saison | 205 | Infos | Saison et dangers |
| 15 | Dangers et précautions | 183 | Infos (3 premiers risques aussi dans l'Aperçu) | Saison et dangers |
| 16 | Bons plans | 116 | Infos | Saison et dangers |
| 17 | Ta préparation (anneau, A–D, conseils, jour J, semaine) | 1 921 | Prépa (A–D visibles, le reste replié) | Préparation |
| 18 | Matériel conseillé | 645 | Prépa (« possédé » = inventaire) | Matériel |
| 19 | À vérifier avant de partir | 89 | Infos | Infos pratiques et sources |
| 20 | Sources | 214 | Infos | Infos pratiques et sources |
| + | Fermeture prévue/actuelle (conditionnelle, ⛔) | — | Bandeau en tête de l'Aperçu | bandeau en tête |

Choix : j'ai pris 5 onglets (Aperçu · Itinéraire · Prépa · Sortie · Infos) plutôt que les 4 de l'audit, pour que « Sortie » (horaires, météo, trace) ne se perde pas dans l'Aperçu. « Terrain » n'est pas gardé comme nom d'onglet, pour ne pas le confondre avec le mode du même nom.
La check-list « dans le sac » n'est plus sur la fiche : elle vit dans le Mode Sortie (C2) ; la fiche garde seulement « possédé » (inventaire). Au passage, C2 n'est pas fait en v43 : le sac de Jour J (`jj.bag`) et la check-list d'Équipement (`SAC_KEY`) sont encore deux jeux de cases.

## Correspondance Jour J / Terrain → Mode Sortie
| Aujourd'hui | Mode Sortie A (étapes) | Mode Sortie B (sous-onglets) |
|---|---|---|
| Jour J : titre + « Je pars maintenant » / « Trop tard » | Avant (A1) / Trop tard (A1) | onglet Sortie (B1) |
| Jour J : horaires départ/demi-tour/retour (`planHoraire`) | Avant ; rappel dans En marche | onglet Sortie + onglet Soleil |
| Jour J : météo au sommet | Avant | onglet Sortie |
| Jour J : sac (cases de 40 px) | Avant : check-list unique, cases 30 px, lignes 48 px | onglet Sortie |
| Jour J : ± 15 min, compte à rebours | En marche (A2) | onglet Sortie (état en marche) |
| Jour J : partager ma position | En marche : tuile « Ma position » | onglet Sortie / SOS |
| Jour J : « Sommet atteint » / « Terminer la sortie » | barre du bas En marche (Sommet atteint, Terminer) | barre du bas |
| Jour J : Secours 112 | pastille SOS + feuille (A4) | pastille SOS + onglet SOS (B4) |
| Fiche : « Prévenir un proche » (SMS) | Avant | onglet Sortie |
| Terrain › AR (caméra, 15/23/50 mm, cap) | En marche : tuile « Viseur AR » | onglet AR (B3) |
| Terrain › Trace (GPX, Enregistrer/Arrêter, profil, carte) | En marche : carte « Trace en cours » ; import GPX dans la fiche (Itinéraire) | onglet Trace (B2) |
| Terrain › Soleil (éphémérides, demi-tour conseillé) | tuile « Soleil » | onglet Soleil (B5) |
| Terrain › SOS (112, SMS 114, strobo, position) | feuille SOS (A4) | onglet SOS (B4) |
| Terrain › « Quitter » | ✕ 48 px, avec garde pendant l'enregistrement | idem |
| Retour de sortie (feuille « Créer la séance ») | Retour (A3) | même feuille |

Mon avis : fiche A (onglets), plus lisible et plus court que B. Pour le Mode Sortie, A est plus clair pour un usage rare (on suit les étapes), B colle mieux au code actuel (Terrain a déjà 4 onglets, il en aurait 5). Un hybride est possible : étapes Avant/Retour comme A, onglets B uniquement pendant « En marche ».

## Constats du lot 3 couverts
N2 (A1–A4, B1–B5) · N3 (Fiche A/B + tableau) · N7 (en-tête avec nom du sommet, retour explicite, origine « depuis Objectifs », 320 px sans surtitre) · A2 (cibles 48–56 px dans le Mode Sortie, 44–48 px dans la fiche) · R3 (plein soleil) · A5/A6 (Harmonisation + icônes SVG dans toutes les maquettes) · R2 (1280 px) · C2 (check-list unique dans Avant). P1 (rendu paresseux) n'a pas d'écran : voir ci-dessous.

## Remarques techniques (zone rouge), lues dans le code v43.0
**Ce que la fusion toucherait, point par point**
1. `TERRAIN.start(n)` est tout-ou-rien : il affiche `#terrainMode`, ajoute `body.terrain-on`, charge la trace, puis lance GPS, gyroscope **et caméra**, la boucle `requestAnimationFrame` et `TRAP.on`. Ouvrir « Avant » via `start()` demanderait donc caméra et position avant même le départ. Il faut que l'écran Avant fonctionne capteurs éteints.
2. `TERRAIN.stop()` coupe tout et masque ; `show()` l'appelle dès qu'on change de page (`if(p!=='terrain'&&TERRAIN.isOpen()) TERRAIN.stop()`). L'enregistrement `rec.pts` n'est qu'en mémoire : tout arrêt perd la trace (déjà signalé en v42). Le Mode Sortie doit garder la sortie de l'écran En marche : ✕ et Retour Android demandent « Terminer et créer la séance / Continuer / Abandonner ».
3. `TERRAIN.paint()` écrit par identifiants (`trHud`, `trRise`, `trPos`, `trSms`, `trTrackStat`…) en testant chaque nœud : il tolère les éléments absents. `renderAll` l'appelle seulement si `TERRAIN.isOpen()` (`isOpen` = `#terrainMode` non masqué).
4. Jour J est une surcouche `#jjMode` : état dans `jjState()`/`jjSave()` (localStorage : `n, start, sum, adj, bag`), `jjOpen` fait `history.pushState({jj:1})`, `jjClose(fromPop)` fait le `history.back()` correspondant, la branche `popstate` dédiée appelle `jjClose(true)`, et `show()` ferme Jour J dès qu'on quitte la page `sum` (`if(prev==='sum'&&p!=='sum') … jjClose(true)`). Le Mode Sortie lancé depuis l'accueil ou Plus (sans fiche) ne peut pas dépendre de cette règle. Terrain, lui, ne pousse aucune entrée d'historique : d'après le code, Retour Android depuis Terrain ne ferme pas l'écran (à vérifier sur téléphone).
5. Rechargement SW : dans `controllerchange`, la liste `busy` contient `!$('jjMode').hidden`, `TERRAIN.isOpen()`, `RETOUR.isOpen()`, `procheDlg`, etc. Tout nouveau conteneur doit y figurer, sinon la page se recharge en pleine sortie (trace perdue).
6. `renderAll` : `renderSummit(curSum)` **réécrit tout `#sumBody`** à chaque appel. Les onglets/sections repliables doivent donc garder leur état dans une variable (`sumTab`, `sumOpen`), pas dans le DOM. `renderAll` ne repeint pas Jour J (c'est `jjTick` toutes les 15 s qui le fait).
7. Fiche : plusieurs fonctions visent des identifiants de la fiche (`#safeBlock/#safeWx/#safeVerif`, `#sumWx`, `#sumMap/#sumMapNote/#sumStaticMap`, `#trSheetProf`, `#sumDayJ`, `#ascCard`, `#planCard`, `#trCard`) et `#sumBody` a une délégation de clics (`data-jjopen`, `data-terrain-open`, `data-proche`, `planClick`). Piège : un onglet masqué en `display:none` donne `clientWidth = 0` aux canvas (profil de trace) et fausse la carte Leaflet (`invalidateSize` nécessaire).
8. N7 : `show()` réécrit le titre avec `TITLES[p]` à chaque navigation ; le titre « nom du sommet » doit être posé après `show('sum')`. `sumFrom`/`PARENT_TAB` gardent déjà l'onglet d'origine allumé dans la barre ; il manque seulement l'explicite « depuis Objectifs » et le retour dans l'en-tête.

**Façon additive qui garde ces contrats (recommandée)**
- **Fiche (PR 1, hors zone rouge)** : garder `renderSummit` et tous les identifiants, rendre les 5 panneaux d'un coup, n'en afficher qu'un par classe CSS (`sumTab`). Après un changement d'onglet, redessiner le profil et appeler `invalidateSize` sur la carte. Le bouton « Mode Jour J » devient « Partir ». Le rendu paresseux (P1) reste hors périmètre.
- **Mode Sortie (PR 2) = conteneur qui réutilise TERRAIN tel quel** :
  - `MS` (nouveau, `#sortieMode`) porte les phases **Avant** et **Fin** ; **En marche** reste `#terrainMode` inchangé.
  - Avant ne lit que des fonctions pures existantes : `planHoraire`/`planPhrase`/`terrainPlan`, `jjParts`/`jjShownMin` (renvoient du HTML, sans DOM), `jjWxHTML`, `sacList`/`sacState`/`sacBought`, `procheOpen`. Il écrit l'état avec `jjSave` (même clé, même format) pour rester compatible avec Jour J.
  - « Partir » : `jjSave({start:Date.now()})`, puis `TERRAIN.pendingN=n; show('terrain')` (exactement ce que fait la fiche aujourd'hui), puis `TERRAIN.recStart()` si la trace est activée. `TERRAIN.start/stop/paint` ne sont pas modifiés.
  - Fin : `TERRAIN.recStop()` appelle déjà `RETOUR.open(track)`. La feuille « Créer la séance » existe donc, on ne fait que la restyler.
  - Variante B : ajouter dans `#terrainMode` un 5e `data-trtab="sortie"` + `data-trpane="sortie"` (peint par `MS`), la pastille SOS dans `.trtop`, du CSS (cibles ≥ 48 px, classe de thème). `TERRAIN.tab()` et `paint()` ignorent déjà ce qu'ils ne connaissent pas.
  - Jour J (`jjOpen`, `jjClose`, `{jj:1}`, la règle de `show()`) reste en place, simplement plus relié depuis la fiche : on le retire dans une version ultérieure, quand le Mode Sortie a été éprouvé (zéro risque sur les tests existants).
  - Thème « Plein soleil » : classe sur `#sortieMode`/`#terrainMode`, réglage local (localStorage), jamais dans `DB`.
- **Ce qui reste en zone rouge, à valider avec toi avant de coder**
  1. Un jeton dans la liste `busy` du SW : `||MS.isOpen()` (seule modification possible du report de rechargement). Alternative sans toucher cette ligne : faire vivre toutes les phases dans `#terrainMode` (`isOpen()` suffit alors), mais Avant doit être affiché sans appeler `start()` : le Mode Sortie dépose lui-même `terrain-on` et `TRAP.on`, ce qui est plus fragile.
  2. Historique : une entrée `{ms:1}` pour le Retour Android, dans un `addEventListener('popstate')` **séparé** (on ne modifie pas la chaîne existante). Sans entrée, Retour quitte la sortie : il faut la garde « Terminer / Continuer / Abandonner ».
  3. `renderAll` : aucun changement si `MS` se repeint par son minuteur de 15 s et par ses événements ; sinon une ligne `if(MS.isOpen()) MS.paint()` (même forme que `TERRAIN.paint()`).
- **Données** : DATA_VERSION reste 4 et le format gist inchangé. Rien de neuf n'est synchronisé : état de sortie (`jjState`), check-list (`SAC_KEY`), trace (`TERRAIN_KEY`), contact « Prévenir un proche » et thème restent en localStorage hors `DB`. C2 : lire l'ancien `jj.bag` pour une sortie déjà commencée au moment de la mise à jour, écrire seulement `SAC_KEY`.
- **Tests à prévoir** : un test par contrat (démarrer Avant sans caméra ni GPS, arrêt sans perte de trace, report du rechargement SW, retour Android, plusieurs `renderAll` pendant un onglet ouvert), dans les deux fuseaux.
