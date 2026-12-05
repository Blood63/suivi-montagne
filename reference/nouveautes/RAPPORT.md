# Maquettes — 5 nouveautés pour Suivi montagne

Rien n’a été modifié dans le dépôt, rien n’a été poussé ni publié. Les fichiers sont uniquement dans `/workspace/maquettes-nouveautes/`.

Format : téléphone 407×874 CSS, rendu Chrome headless à DPR 3 (PNG 1221×2622). Style calqué sur l’appli réelle (variables `:root`, Outfit, cartes, boutons soleil, pastilles glacier, barre d’onglets v41 avec Terrain).

Sauvegarde lue (lecture seule) : `/workspace/backup-out/suivi-montagne-20261128-092953.json` (`version` / DATA_VERSION = 4).

---

## Liste des PNG

- `/workspace/maquettes-nouveautes/Vue-ensemble.png` — Vue d’ensemble des huit écrans, pour comparer d’un coup les variantes.
- `/workspace/maquettes-nouveautes/1A.png` — Après l’enregistrement d’une trace en mode Terrain, une feuille remonte et propose de créer la séance déjà remplie.
- `/workspace/maquettes-nouveautes/1B.png` — Même idée en page pleine : profil de la trace, chiffres, BPM à compléter, puis ajout au journal.
- `/workspace/maquettes-nouveautes/2A.png` — Sur la fiche Cabaliros, feu orange (météo + demi-tour), heure limite 13:10, et les quatre conditions du jour.
- `/workspace/maquettes-nouveautes/2B.png` — Les mêmes feux dans la liste des objectifs : orange si une date est posée, neutre sinon, vert une fois le sommet gravi.
- `/workspace/maquettes-nouveautes/3.png` — Checklist de sac « hiver » pour Cabaliros, dressée depuis l’onglet Équipement, avec alerte sur le matériel pas encore acheté.
- `/workspace/maquettes-nouveautes/4.png` — Écran « Prévenir un proche » : contact, heures de retour et d’alerte, aperçu du SMS, bouton qui ouvre l’appli Messages du téléphone.
- `/workspace/maquettes-nouveautes/5A.png` — Bilan 2026 en tableau de bord : totaux, courbe de D+ hebdomadaire, plus belle sortie, mini-carte.
- `/workspace/maquettes-nouveautes/5B.png` — Même bilan raconté autrement : la sortie du 7/11 en héros, puis les totaux et la carte.

Les HTML sources (`1A.html` … `5B.html`) et `base.css` sont à côté, pour retoucher une maquette sans repasser par l’appli.

---

## Données réelles vs données d’exemple

**Viennent de la sauvegarde du 28/11/2026**

- Objectifs atteints : Puy de Dôme, Sentier des Muletiers, fait le 6/11 ; Puy de Dôme, Sentier des Chèvres, fait le 7/11. Puy de Sancy et La Rhune sont « À préparer », sans date. Le Puy de la Vache (n° 13) est « Fait » le 16/12/2025, donc hors bilan 2026.
- Totaux 2026 (63 séances, sans double compte du mois de septembre saisi aussi en `legacyManualMonths`) : 285,5 km, D+ 5 807 m, 61 h.
- Plus belle sortie : journée du 7/11 au sentier des Chèvres, en regroupant les 3 traces Mi Fitness du jour (11,12 km, D+ 776 m, 3 h 38, BPM moyen pondéré ≈ 136).
- Courbe de forme : D+ réel par semaine ISO, de S37 (début septembre) à S46 ; pic en S45 (D+ 1 546 m, la semaine des deux voies).
- Équipement : noms, catégories et état acheté / pas acheté sont ceux de la sauvegarde (chaussures, polaire, veste, bonnet, gants, gants chauds, hydratation, bâtons, sécurité déjà achetés ; guêtres, thermique, surpantalon, lunettes, sac 25–30 L, etc. non achetés).
- Fiches : noms, altitudes, départs et distances officiels viennent du catalogue de l’appli (Cabaliros n° 11, départ au terminus de la piste de Sireix, 2 334 m, etc.).

**Données d’exemple (plausibles, clairement présentées comme telles)**

- Sortie Cabaliros du samedi 12/12/2026 (trace `cabaliros-20261212.gpx`, 11,4 km, D+ 752 m, 5 h 12, 2,2 km/h, 1 648 → 2 334 m) : ce sommet n’est pas encore dans les objectifs de la sauvegarde. Choisi pour rester cohérent avec les maquettes Terrain déjà montrées.
- BPM laissé vide, à compléter, comme demandé.
- Météo du 12/12 au Cabaliros (−6 °C, vent NW 55 km/h / rafales 75, isotherme 0 °C à 1 650 m, orage faible) : inventée, aucun appel réseau. Heures de soleil 08:13–16:58 et demi-tour 13:10 reprises des maquettes Terrain.
- Cases cochées de la checklist : scénario (on coche ce qu’Émilien possède déjà).
- Contact « Marie (exemple) », heures de retour 15:30 et d’alerte 16:30, texte du SMS.
- Mini-carte : schéma de la Chaîne des Puys, pas un fond IGN ni un vrai tracé GPS (la sauvegarde n’a pas les traces).

---

## Remarques techniques par idée

Rappel zone rouge : format des données / DATA_VERSION = 4, fusion des plans, critère p0, musculation hors critère C, traces Terrain déjà hors export/gist, CSP, `esc()`.

### 1. Retour de sortie automatique
Pas de changement de format si on se contente de créer une séance dans le schéma actuel (`date`, `type`, `dist`, `dplus`, `dur`, `bpm`, `notes`…) et de passer l’objectif à « Fait » avec `dateRealisee`. DATA_VERSION peut rester à 4. La trace GPX reste dans `suiviMontagne.v1.terrain`, déjà exclue de l’export et du gist. La feuille 1A reprend le composant `#p-add` déjà utilisé pour ajouter une séance ; la page 1B est un parcours dédié, un peu plus pédagogique. Le BPM ne doit pas être inventé.

### 2. Météo et conditions sur la fiche
Point important : **il n’est pas nécessaire d’ouvrir `connect-src`**. La CSP actuelle autorise déjà `https://api.open-meteo.com`, et le mode Jour J affiche déjà la météo au sommet (température, rafales, pluie, code temps, risque d’orage), avec cache local `KEY+'.wx'`. Ce qu’il faudrait ajouter : l’isotherme 0 °C (`freezing_level_height` chez Open-Meteo, toujours sans clé ni nouveau domaine), et un feu vert / orange / rouge qui combine cette météo avec l’heure de demi-tour du mode Terrain. Le cache doit rester sur l’appareil, pas dans le gist. Hors-ligne : afficher la dernière copie datée, comme Jour J le fait déjà. Aucun appel dans ces maquettes.

### 3. Checklist de sac par sortie
Jour J a déjà une liste de sac dressée depuis `OBJ_GEAR`. Ici on part de l’onglet Équipement (état acheté réel), on l’adapte au type été / hiver / bivouac, et on signale ce qui n’est pas encore acheté. Pour l’état des cases, le plus sûr est une clé locale du même genre que les traces Terrain (exclue de l’export et du gist), afin de ne pas toucher à DATA_VERSION. Si un jour on veut synchroniser ces listes, il faudra un champ optionnel additif, toujours sans monter la version.

### 4. Prévenir un proche
Pas d’appel réseau : l’appli prépare le texte et ouvre un lien `sms:` (l’utilisateur envoie lui-même depuis Messages). Aucun impact CSP. Le contact et le numéro sont des données personnelles : les garder dans une préférence locale, jamais dans le gist public, jamais dans le code. Jour J propose déjà « Partager ma position » ; cet écran est plus cadré (itinéraire, départ, retour prévu, heure d’alerte).

### 5. Bilan de saison
Aucun nouveau format : tout se calcule à partir des séances et des objectifs déjà là. DATA_VERSION inchangée, CSP inchangée. Bien distinguer le volume de toute la saison (marches + tapis + sorties) et les jours en montagne (ici deux voies sur un seul sommet). La « plus belle sortie » du 7/11 est un regroupement de 3 imports Mi Fitness du même jour, pas une séance unique — le mockup le dit. Une vraie mini-carte de traces demanderait des GPX ; aujourd’hui il n’y en a pas dans la sauvegarde.

---

## Recommandation de suite (quand Émilien aura choisi)

Les points 1, 3 et 5 restent entièrement hors ligne et dans le format actuel : ce sont les plus simples et les plus sûrs. Le point 2 s’appuie sur une brique déjà en place (Open-Meteo + Jour J). Le point 4 est petit, à condition de ne jamais envoyer le contact dans le gist.

Rien n’est à coder tant qu’il n’a pas choisi les variantes (1A ou 1B, 2A ou 2B, 5A ou 5B) et donné son feu vert.
